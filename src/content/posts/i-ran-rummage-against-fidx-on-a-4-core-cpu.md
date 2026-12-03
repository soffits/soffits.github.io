---
title: "I ran rummage against fidx on a 4-core CPU: rummage finds more, fidx answers faster"
description: "Same files, same queries, same small machine with no GPU. rummage scored 0.92 and 0.80 nDCG@10 on SciFact and Korean MIRACL against fidx's 0.83 and 0.46. fidx answers in half the time and uses a fifth of the memory at query time."
pubDatetime: 2026-12-03
tags: ["rummage", "search", "benchmarks", "local-first"]
---

I write [rummage](https://github.com/soffits/rummage) for myself: a command-line tool that searches my notes, documents and old chat logs by meaning, on a small home server with no GPU. Before telling anyone else about it I wanted to know how it stacks up against the tool closest to it, [fidx](https://github.com/williamliu-ai/fidx). fidx is also local, CPU-only, hybrid keyword plus vector search over text files, and its README is better than mine in several places. So I installed both on one machine and ran them over the same files.

## The setup

The machine is a 4-core VM with 11 GB of RAM and no GPU. Each tool got 2 threads and ran alone, with indexing at low priority. I ran each once. Another index job was running on the box at low priority the whole time, so the timings are a little pessimistic for both. The quality numbers don't depend on that.

rummage was 0.33.0, using EmbeddingGemma 2 through llama.cpp. fidx was 0.2.1, installed fresh into an empty virtualenv with its default profile (a 768-dimension nomic model on ONNX). I didn't try its `e5-768` profile or its optional reranker.

The two corpora are public, with one Markdown file per document:

- SciFact from BEIR: all 300 test queries over 1,500 documents.
- MIRACL Korean: the first 100 dev queries over their 1,362 judged passages, so each question competes against its own hard negatives.

Both are about the size of a big notes folder. I didn't run anything near 100,000 documents on both tools, so this says nothing about that scale.

## Finding things

| nDCG@10 | rummage | fidx |
|---|---|---|
| SciFact | **0.922** | 0.833 |
| MIRACL Korean | **0.795** | 0.458 |

Recall@10 tells the same story: 0.967 against 0.929 on SciFact, and 0.946 against 0.607 on Korean. On the Korean set fidx's top ten missed the right passage for four questions in ten. The 95% bootstrap intervals don't overlap on either set.

Most of that gap is the embedding model, not the ranking code. In an earlier run, plain nearest-neighbour search with the same model scored within a point of rummage's whole pipeline on SciFact. The hybrid ranking adds one to three points over plain cosine on English sets and three to six on Korean. The ranking is adapted from [DigUp](https://github.com/ARahim3/DigUp), a desktop app that does the same job. The two parts I'd point to, z-scoring the similarities and boosting exact word matches, come from it. EmbeddingGemma 2 covers over 100 languages, and fidx's default model is English-leaning, which is what the Korean column shows.

## Answering a query

| SciFact | rummage | fidx |
|---|---|---|
| query, warm daemon, median | 286 ms | **139 ms** |
| CPU time per query | 806 ms | **368 ms** |
| daemon memory | 500 MB | **340 MB** |
| query with no daemon, median | 1,238 ms | **675 ms** |
| index size | 18.1 MB | **11.3 MB** |

fidx is about twice as fast and half as heavy once the index exists, and the Korean run gave the same ratios. These are whole CLI calls, Python start-up included. fidx's README quotes 18 to 49 ms for a query inside the process, which I didn't measure.

I expected to lose here, and rummage's number still bothers me. A warm query spends about 425 ms of CPU in the client and 381 ms in the daemon, which is a lot for a lookup. I think much of the client time is imports that the search path doesn't need, and I haven't looked at why the daemon takes so long. Both are on the list.

## Building the index

fidx is quicker to index English (12.7 minutes against 18.6 for SciFact) because its model is smaller. On Korean rummage was a little quicker (8.9 minutes against 10.0), and I didn't check why. The memory numbers surprised me the other way: while indexing, rummage peaked at about 650 MB and fidx at 2.9 GB, with both limited to 2 threads. On a small box that decides whether you can leave the index running while doing something else.

The install is heavier for rummage too, about 750 MB with its text model, against about 430 MB for fidx.

## What I take from it

If your files are English text, you want the fastest answers and a small install, fidx is the better pick today, and it has things rummage lacks, like a prebuilt-wheel install on every platform and a `doctor` command. If you have notes in more than one language, or you care more about the right passage being in the top ten than about 150 milliseconds, rummage does better. I'm taking fidx's warm daemon and its token-budgeted JSON output as things to build into rummage, and a lighter query path is on my list.

Everything is one run on a shared machine, so treat the timings as approximate. The corpus recipes are in the repo's `bench/` folder; the small script that did the timing isn't published yet.
