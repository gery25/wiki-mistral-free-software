---
title: "8. Comparison"
description: "Case study on Mistral AI"
published: true
date: 2026-12-31T12:00:00.000Z
tags: mistral, free-software
editor: markdown
dateCreated: 2026-12-31T12:00:00.000Z
---

## a) With other downloadable-weight models

| | Mistral | OLMo 3 (Ai2) | gpt-oss (OpenAI) | Llama 4 (Meta) |
|---|---|---|---|---|
| Licence | Apache 2.0 or Ecosystem | Apache 2.0 | Apache 2.0 | Llama Community |
| Level | L3 and L4 | L1 | L3 | L4 |
| Publishes data | No | Yes | No | No |
| Authors in its repository | 68 (mistral-common) | 44 (OLMo-core) | 65 (gpt-oss) | Not measured |
| Outside code | Depends on the repository | Yes | Bug fixes only | Not checked |
| When to choose it | European provider and own deployment | Research or auditing | Simple licence without limits | Poor fit: excludes the EU |

| Model | Pros | Cons |
|---|---|---|
| Mistral | European, broad catalogue, own deployment | No published data; stricter licence on new models |
| OLMo 3 | The most transparent: weights, code and data recipe | Smaller community and commercial offering |
| gpt-oss | Simple licence | Barely accepts outside code |
| Llama 4 | Very widespread ecosystem | 700 million user threshold and EU exclusion |

Sources: AI Tools tables [14] and Git histories [12]. "When to choose it", pros and cons are our own criteria.

## b) With similar projects on the same forge (GitHub)

| Repository | Stars | Forks | Licence | Status |
|---|---|---|---|---|
| openai/gpt-oss | 20,500 | 2,200 | Apache 2.0 | Active |
| QwenLM/Qwen3 | 27,700 | 2,100 | Apache 2.0 | No archive notice |
| meta-llama/llama-models | 7,700 | 1,400 | Specific to each model | No archive notice |
| allenai/OLMo | 6,700 | 805 | Apache 2.0 | Replaced by OLMo-core |
| mistralai/mistral-inference | 10,800 | 1,100 | Apache 2.0 | Archived |
| mistralai/mistral-common | 950 | 186 | Apache 2.0 | Active |

Approximate figures, from snapshots of October and November 2026. The repositories are not equivalent (some host models and others tools), so stars only give an idea of visibility.
