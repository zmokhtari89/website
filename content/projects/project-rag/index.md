+++
title = "From History to Story: A RAG Pipeline"
description = "Multi-agent retrieval and generation, turning historical events into children's stories."
date = 2026-06-02
weight = 5

[extra]
thumbnail = "thumb.png"
tags = ["LangGraph", "RAG", "Prompt Engineering", "Sentence Transformers", "LLM", "Docker", "Python"]
+++

## Problem

Large language models can write fluent prose, but on their own they hallucinate facts — a serious problem when the goal is to retell *real* history to children. The fix is to ground generation in retrieval: find a real event first, then let the model rewrite it.

## Approach

A small multi-agent pipeline built with **LangGraph**:

- A **Searcher agent** embeds the user's query, finds the most similar historical event via cosine similarity over ~500 pre-computed embeddings (`all-MiniLM-L6-v2`, 384-dim), and returns the matching event.
- A **Writer agent** takes the retrieved event and rewrites it as a short story for ages 5–8, with constraints on length, vocabulary, content filtering, and ending tone.
- A **Supervisor** orchestrates the handoff between the two.

Generation uses a Groq-hosted Llama model for low-latency responses (1–2s). Every interaction is logged for evaluation.

## Example

> **Query:** what is deep blue? tell me a story about it!
>
> **Retrieved event:** Deep Blue versus Kasparov, 1996, Game 1
>
> **Generated story:** Once upon a time, a super-smart computer named Deep Blue played chess against a world champion named Garry Kasparov. In their first game, Deep Blue made a clever move that surprised everyone…

## Code

Full source, dataset, and Docker setup: [github.com/zmokhtari89/historical_event_storyteller](https://github.com/zmokhtari89/historical_event_storyteller)