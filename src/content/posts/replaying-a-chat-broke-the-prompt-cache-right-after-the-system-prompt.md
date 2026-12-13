---
title: "Replaying a chat broke the prompt cache right after the system prompt"
description: "A follow-up message sent 46 seconds after a warm turn cached only 4,608 of 30,389 input tokens. Two replay shortcuts in OpenBrowserAgent's history builder were rewriting every past message behind the SDK's back."
pubDatetime: 2026-12-13
tags: ["llm", "agents", "prompt-caching", "browser-extensions"]
---

On December 6 I was reading an exported chat trace from `OpenBrowserAgent`, a browser extension I help work on. Turn one had made 14 model calls at roughly an 80% cache hit rate, which looked healthy. Then a follow-up message went out 46 seconds later, and the first call of turn two sent 30,389 input tokens with only 4,608 cached. Everything past the system prompt and tool schemas was being processed at full price again.

Prompt caches don't expire in 46 seconds, so the prefix had to be changing between turns. Within turn one, calls 2 through 14 stayed warm because the agent loop held the live in-memory message array. Once the turn finished, the chat was saved to storage, and turn two rebuilt the conversation from saved `ChatMessage` rows in `history.ts`. Fixing the miss turned up three separate ways that replay path was changing earlier messages.

## Checking the counter first

Before touching history replay, I checked whether the extension was misreading OpenAI Responses usage fields. It wasn't. The extension talks to providers through `@earendil-works/pi-ai` (1.7.0), whose `openai-responses-shared.js` maps `usage.input_tokens_details.cached_tokens` straight into `cacheRead`, and `run-usage.ts` sums that field accurately. The 15% hit rate on turn two was real.

## The first message changed shape on replay

In `src/background/message-helpers.ts`, `renderMessageText()` took a `latest` boolean:

```ts
export function renderMessageText(
  message: ChatMessage,
  options: {
    latest: boolean;
    attachments: UploadedAttachment[];
    skills: Skill[];
  },
) {
  if (options.latest && message.role === "user")
    return renderLatestUserMessage(message, options);
  const picked = pickedSkillsFromMetadata(message.metadata)
    .map((skill) => skillSource(skill.name))
    .join(", ");
  return [
    picked && `[The user picked ${picked} for this message.]`,
    ...selectedTextsFromMetadata(message.metadata).map(renderSelectedText),
    message.content,
    renderAttachmentContext(getUploadedAttachments(message)),
  ]
    .filter(Boolean)
    .join("\n\n");
}
```

During turn one, the user's message had `latest: true`. `renderLatestUserMessage()` wrapped it in `<message_context>` (working tab, timestamp, attached tabs or files), `<message>`, any picked skill bodies, and `<request_instructions>`. On turn two, that exact same message was no longer last in the array, so `latest` flipped to `false`. Replay dropped the wrapper tags, dropped `<message_context>` and `<request_instructions>`, replaced picked skill bodies with a one-line `[The user picked ...]` note, and left earlier user image attachments out because saved attachment records held only an id without hydrated image data.

That diverged at message zero, right after the ~4,608 tokens of system prompt and tool definitions.

## A synthetic provider string fooled the SDK

Even with user messages fixed, assistant turns would still have busted the cache right after them. Every replayed assistant message in `history.ts` got a hardcoded provider label:

```ts
const REPLAYED_PROVIDER = "openbrowseragent-history";

function replayedReply(
  message: ChatMessage,
  options: HistoryOptions,
  content: AssistantMessage["content"],
  toolUse = false,
): AssistantMessage {
  return {
    ...assistantMessage(options.model),
    provider: REPLAYED_PROVIDER,
    content,
    stopReason: toolUse ? "toolUse" : "stop",
    timestamp: message.createdAt,
  };
}
```

That looked harmless when reading `history.ts` alone. Inside `@earendil-works/pi-ai`'s `transform-messages.js`, though, every provider adapter checks whether an assistant message came from the same model that is about to answer next:

```js
const isSameModel = assistantMsg.provider === model.provider &&
    assistantMsg.api === model.api &&
    assistantMsg.model === model.id;
```

Because `assistantMsg.provider` was `"openbrowseragent-history"`, `isSameModel` was always `false`, even when turn two ran on the same model 46 seconds later. `transformMessages()` treated every replayed turn as a cross-model handoff from a foreign provider. It dropped every thinking and encrypted reasoning block, stripped text signatures and Gemini's `thoughtSignature` on tool calls, and ran `normalizeToolCallId()` on every tool call id. On OpenAI Responses, where live tool call ids carry both ids separated by a pipe (`call_id|fc_id`), a foreign source either replaced the pipe with an underscore or hashed the item id into a new `fc_<hash>`.

On top of that, `history.ts` didn't save the original reasoning blocks, signatures or raw tool arguments in the first place, and it unconditionally ran `shrinkArguments()` on tools marked `compactArgs` during replay even when context masking hadn't fired during turn one.

None of those looked wrong when I read `history.ts` on its own. Dropping old `<message_context>` blocks and shrinking old tool arguments even looked like sensible cleanup, and tagging replayed rows with `"openbrowseragent-history"` seemed explicit enough. Against a prefix cache, every one of them meant throwing away the cached conversation at the turn boundary.

## Keeping replay byte-identical

The fix was to save what went over the wire instead of reconstructing an approximation of it.

For user messages, the runtime now stores `metadata.modelText` (the exact rendered text sent on the live turn) and rehydrates earlier user image attachments from storage before calling `historyMessages()`. When `latest` is `false`, `renderMessageText()` returns `metadata.modelText` verbatim.

For assistant turns, the stream path records `metadata.replay` (`provider`, `api`, `model`, and per-step `thinkingLevel`) along with per-part replay fields (`signature`, `redacted`, `namespace`, `rawInput`, `step`) for live model responses. `history.ts` replays each step in chronological order with its real model identity. If someone switches models mid-chat, `isSameModel` is genuinely `false` and Pi's cross-model normalization still cleans up incompatible blocks. Unconditional `shrinkArguments()` is gone from `history.ts`; argument shrinking stays inside `createContextEngine` masking, where the policy belongs.

To stop this from slipping back in, I added multi-turn tests against a local fixture HTTP server for OpenAI Responses, OpenAI Chat Completions, Anthropic Messages, and Google `generateContent`. Each test runs turn one through storage, runs turn two, and checks that turn two's first request carries turn one's last request as a byte-identical prefix (ignoring Anthropic's moving `cache_control` marker). For Google, I also mutated a throwaway copy to drop `thoughtSignature` on replay to be sure the test failed.

## Checking it live on three protocols

Unit tests only prove the wire payloads match; I still wanted real cache counters back from live APIs. I ran a two-turn eval task (`ledger-follow-up`, where turn one reads a fixture ledger page and sums a column, and turn two asks a short follow-up right after) across three protocols and dumped every request body alongside the returned usage.

On OpenAI Responses (`gpt-6.1-sol`), turn one ended on call 3 at 15,114 input tokens. Turn two's first call sent 15,269 tokens and read 14,976 from cache. OpenAI caches in 128-token blocks, and `floor(15114 / 128) * 128` is 14,976, so turn two hit the exact ceiling. In a real chat after the release, a follow-up turn cached 40,320 of 41,377 tokens (97%).

Anthropic Messages (`claude-sonnet-5-5`) behaved the same way. Turn one ended on call 3 at 18,976 input tokens, and turn two's first call sent 19,169 tokens, read 18,974 from cache, and wrote 191 new tokens for the follow-up message.

Google `generateContent` (`gemini-4-hydrogen`) gave me a brief scare at first. Turn one ended on call 3 at 14,985 input tokens, and turn two's first call sent 15,209 and cached 12,936, leaving 2,049 tokens of turn one uncached. Diffing the dumped JSON showed `systemInstruction`, `tools`, `generationConfig`, and `contents[0..4]` were byte-identical, `thoughtSignature` included. Looking back at call 3 inside turn one cleared it up: call 3 had cached 12,438 of call 2's 14,487 tokens, and call 5 inside turn two cached 13,160 of call 4's 15,209. The exact same 2,049-token shortfall appeared on every call, inside a turn just as much as across turns, so whatever kept that tail uncached was upstream of the extension.

## Why an 85% cache rate can still be the ceiling

Looking at traces after the fix also made me stop reading session cache percentages at face value. One real 9-call first turn on `gpt-6.1-sol` sent 91,898 input tokens across those nine calls and cached 78,464 of them (85%). At a glance, 15% uncached still looks like something leaked.

It didn't. In a multi-call agent turn where each request appends to the last, every token has to be sent uncached at least once. Total uncached input across a turn can never be lower than the size of the final request. That turn peaked at 13,058 tokens and paid 13,434 uncached, basically sitting on the floor. A short turn with a large page snapshot midway can sit at 50% cached and still be completely healthy, while a 14-call turn one at 80% can hide a broken turn-two replay that drops to 15%.

I don't trust headline cache ratios anymore unless I know the peak context size next to the uncached sum. For catching replay bugs, the check I rely on now is simpler: dump turn one's last request and turn two's first request, and assert the prefix matches byte for byte.
