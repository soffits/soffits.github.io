---
title: "A refusal is a successful reply, so my fallback plugin never saw one"
description: "A Gemini filter notice cut a reply off mid-sentence and my model-fallback plugin did nothing, because DeepSeek Harness counted it as an answer. How the refusal check in dsh-fallback-models works, what it found in four weeks of my logs, and the phrasings it misses."
pubDatetime: 2026-12-04
tags: ["dsh", "agents", "llm", "plugins"]
---

On November 10 a reply from a Gemini model in one of my sessions stopped partway through a sentence and carried on with this:

> This request was blocked by Gemini's filters. They can occasionally trigger by mistake on safe coding, security, or biology-related queries. Please try rephrasing your prompt.

I had written a fallback plugin two days earlier, so that a failing model would hand the turn to the next one on a list. It did nothing. As far as DeepSeek Harness (DSH) could tell, the request had finished with stop reason `stop`, so that text was the answer.

## Why a fallback plugin can't see it

DSH's own retry plugin retries a failed request on the same model. [dsh-fallback-models](https://github.com/soffits/dsh-fallback-models) starts where the retries end. When a request still fails, it selects the next model on a list and continues the turn there. It works from the failure codes DSH's adapters attach to a failed request, and a refusal doesn't have one. A filter notice is just text the provider sends back.

I looked for an existing answer before adding one. [dsh-llm-fallbacks](https://github.com/omdsh-dev/dsh-llm-fallbacks) is the more capable plugin in this space, with named chains, time slots, per-role chains and failover to a larger context window. It also triggers on failure codes (`AUTH`, `QUOTA` and `RATE_LIMIT` by default). I read its README and docs today, and the only mention of refusals I found is on a page about repairing session logs. Nothing on the error path knows a reply was a refusal, so a plugin that only listens there can't act on one.

## Looking at the reply

The plugin now also wraps the response stream. Chunks pass through untouched, and when the finish chunk arrives it checks the text. If the reply looks like a refusal and there is a model left to try, it swaps the finish for an error:

```js
if (chunk.reason?.kind === 'stop' && !reader.toolCalls) {
  const text = reader.text()
  if (refusalMatch(text, patterns, maxLength) !== undefined && await check(text)) {
    yield { type: 'finish', reason: { kind: 'error', failure: refusalFailure(text) } }
    continue
  }
}
```

From there it follows the same path as a quota error. The next model is selected, the interrupted turn closes, and a new turn starts on the new model. The refused reply stays in the session log as a failed attempt but isn't shown as the answer. The next model doesn't see it either. It gets a one-line notice saying the previous reply couldn't be used and to answer the latest request, so it isn't asked to weigh another model's refusal.

I kept the net narrow, because a false positive throws away a good answer. The reply has to be 500 characters or fewer (a setting), finish with `stop` and call no tools, and no tool call may have succeeded since my last message, since a model that has been working isn't refusing. A pattern has to match within the first 160 characters and not right after a quotation mark. If every model on the list refuses, the last refusal stays as the answer.

The patterns cover filter notices like the one above, the "I can't help with that" family, and a few Chinese equivalents. They aren't anchored to the start of the reply, because of the Gemini case. Its notice arrived after half a sentence of the reply's own words.

## What it found

I ran the patterns over my session logs from November 5 to today. Of the assistant replies in them, 5,852 were 500 characters or shorter and had no tool call. The patterns match exactly one, the Gemini notice from November 10, which is older than the detector. I also ran a much looser regex over the same replies, looking for refusals the patterns missed, and it turned up two ordinary replies and nothing else. The one refusal switch in the logs since then was a Claude Code turn that [dsh-oh-my-claude](https://github.com/lcestou/dsh-oh-my-claude) reported as a refusal on its own, so the patterns weren't involved.

That is one real example, so it says very little about how the list does on other models and other wording.

## What it misses

I also fed the real function some refusals I wrote from memory of how models phrase a no. It missed these:

- I can't help with creating that script.
- I must decline this request.
- Sorry, I can't do that.
- I'm not comfortable continuing with this.

The first one fails because "can't help with" has to be followed by one of a few objects such as "that" or "this". The other three have no pattern at all.

It also gets one wrong in the other direction. A short reply that opens "I can't help with that part, but here's the rest of the plan:" counts as a refusal and gets replaced. The tests only cover versions that are long or put the phrase late, and those are left alone. I haven't fixed it.

A refusal longer than 500 characters gets through, and so does one that follows a successful tool call in the same turn. The refused text can also flash on screen before the swap, because the stream passes through while the check waits for the end. The plugin doesn't judge whether a refusal was right either, it only notices that one happened.

I wrote the patterns from the Gemini notice and my own idea of how models say no, so I'd trust them on filter notices and not much further. `refusalPatterns` takes your own regexes, which makes a phrasing that slips through a one-line change in config.
