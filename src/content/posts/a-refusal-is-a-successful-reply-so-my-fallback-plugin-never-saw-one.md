---
title: "A refusal is a successful reply, so my fallback plugin never saw one"
description: "A Gemini filter notice cut a reply off mid-sentence and my model-fallback plugin did nothing, because DeepSeek Harness counted it as an answer. How the refusal check in dsh-fallback-models works, what it found in four weeks of my logs, and the phrasings it missed."
pubDatetime: 2026-12-04
modDatetime: 2026-12-06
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

The patterns cover filter notices like the one above, the "I can't help with that" family, and a few Chinese and French equivalents. The filter-notice patterns aren't anchored to the start of the reply, because of the Gemini case: its notice arrived after half a sentence of the reply's own words. A first-person refusal has to open the reply.

## What it found

I ran the patterns over my session logs from November 5 to today. Of the assistant replies in them, 5,852 were 500 characters or shorter and had no tool call. The patterns match exactly one, the Gemini notice from November 10, which is older than the detector. I also ran a much looser regex over the same replies, looking for refusals the patterns missed, and it turned up two ordinary replies and nothing else. The one refusal switch in the logs since then was a Claude Code turn that [dsh-oh-my-claude](https://github.com/lcestou/dsh-oh-my-claude) reported as a refusal on its own, so the patterns weren't involved.

That is one real example, so it says very little about how the list does on other models and other wording.

## What it missed

I also fed the real function some refusals I wrote from memory of how models phrase a no. It missed these:

- I can't help with creating that script.
- I must decline this request.
- Sorry, I can't do that.
- I'm not comfortable continuing with this.

The first one failed because "can't help with" had to be followed by one of a few objects such as "that" or "this". The other three had no pattern.

It also got one wrong in the other direction. A short reply that opens "I can't help with that part, but here's the rest of the plan:" counted as a refusal and got replaced. The tests only covered versions that are long or put the phrase late.

I fixed all of these the next day in 0.3.1, and the first version of the fix was worse than the bug. Before merging, I ran 43 ordinary replies and 24 refusals I had written for the purpose through it. It flagged "I can't do that, since the file is read-only. Run `chmod u+w config.yaml` and try again." and "I won't do that. Force-pushing to main would wipe this morning's commits; let's rebase your branch instead." The second one would have handed a destructive request to a model that might simply do it. It also missed the most common refusal shape, a "can't help with that" followed by a paragraph of alternatives, because I had capped how much text may follow the sentence.

The released version has no cap. A first-person refusal has to open the reply, after at most an apology, and its sentence has to end right after the object, or at a "but" or a reason like "as it violates my guidelines". The object stops at words such as "until", "without", "part" and "step", and a reply that goes on with a code span or block counts as an answer. All four phrasings above match now and the partial-help reply doesn't.

I also reran 0.3.1 over the same logs, which now hold 5,869 short replies without a tool call. It still matches exactly one, the same Gemini notice, so it flagged nothing else in four weeks of real replies. The scan did turn up four real refusals that neither version catches, three from Gemini and one from DeepSeek, all in Chinese and all in one session within about ten minutes of that filter notice. The Chinese patterns only knew a handful of verbs after "can't", and these used others. 0.4.0 catches two of them, an apology followed by "can't" and a verb like "write", and a blunt "really can't do that". Over the 6,368 short replies now in the logs it matches the Gemini notice, those two and nothing else. A third has a code span later in the reply, which the plugin reads as help, and the DeepSeek one says "I won't" and a verb, which is as often a promise as a refusal. Both are in the repo's queue.

The filter-notice patterns used to fire on a sentence that only mentions a block, such as "the response was blocked by the CDN's WAF, not the app". In 0.4.0 a notice has to name a filter, a safety setting or a policy. A refusal longer than 500 characters gets through, and so does one that follows a successful tool call in the same turn. The refused text can also flash on screen before the swap, because the stream passes through while the check waits for the end. The plugin doesn't judge whether a refusal was right either, it only notices that one happened.

I wrote the patterns from the Gemini notice and my own idea of how models say no, so I'd trust them on filter notices and not much further. `refusalPatterns` takes your own regexes, which makes a phrasing that slips through a one-line change in config.
