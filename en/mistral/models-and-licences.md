---
title: "2. Models, licences and level of openness"
description: "Case study on Mistral AI"
published: true
date: 2026-12-31T12:00:00.000Z
tags: mistral, free-software
editor: markdown
dateCreated: 2026-12-31T12:00:00.000Z
---

## Architecture

The models are Transformer-based. With Mistral 7B the company introduced two efficiency techniques: grouped-query attention (GQA) and sliding window attention [19]. Later, larger models use mixture of experts (MoE): a router chooses which experts process each token, so only some of the parameters take part in the computation.

## Current open models

| Model | Date | Parameters | Active | Context | Licence |
|---|---|---|---|---|---|
| Mistral 5 Flash (preview) | Dec. 2026 | 422B | 24B | 1M | Mistral Ecosystem |
| Mistral 5 Nano (preview) | Dec. 2026 | 95B | 6.7B | 1M | Mistral Ecosystem |
| Mistral Large 4 | Oct. 2026 | 1,000B | 52B | 1M | Mistral Ecosystem |
| Mistral Small 4 | Mar. 2026 | 119B | 6B | 256k | Apache 2.0 |
| Ministral 3 | Dec. 2025 | 3B, 8B and 14B | All | 256k | Apache 2.0 |

B = billion parameters. Sources: [1][2][3][4].

Mistral 7B, Mixtral, Pixtral, Magistral and Devstral have been retired from the API. Small 4 combines the functions of Magistral, Pixtral and Devstral [4].

**Open weights do not mean that anyone can run them.** An MoE model must be loaded into memory in full, and for Small 4 Mistral requires at least a data-centre server [4]. On a laptop, the realistic option is Ministral 3 (our assessment, based on its size).

## What is open and what is not

| Can be downloaded | Paid or contracted |
|---|---|
| Weights of Mistral 5, Large 4, Small 4 and Ministral 3 | Mistral Studio, the platform and API |
| Mistral Vibe CLI (Apache 2.0) | Vibe assistant plans |
| mistral-common (Apache 2.0) | API-only models, such as OCR 4.1 |
| Cookbook of examples (MIT) | Private deployments and compute capacity |

Beware of the name **Vibe**: it is both the commercial assistant and an open-source terminal tool. We have not found the code of Mistral Studio published; what is open are the clients that connect to its API.

## Implications of the licences

The licence applies to each model and component, not to the Mistral brand as a whole.

| What can I do? | Apache 2.0 (Small 4, Ministral 3) | Mistral Ecosystem (Large 4, Mistral 5) |
|---|---|---|
| Use it inside my company | Yes | Yes |
| Modify and redistribute it | Yes | Yes, keeping the licence notice |
| Integrate it as a feature of my product | Yes | Yes |
| Sell access to the model as a service | Yes | Requires a commercial agreement with Mistral |

The new licence starts from the MIT licence and adds that restriction [3]. Since it limits a type of commercial use, we understand that it does not meet the OSI definition of open source [15], even though the weights can be downloaded. This is our interpretation.

## Level of openness (AI Tools L1 to L6 scale)

| Level | Meaning | What Mistral has |
|---|---|---|
| L1 | Open-source AI | Nothing: it does not publish the data |
| L2 | Open weights, strong copyleft | Nothing |
| L3 | Open weights, permissive licence | Small 4 and Ministral 3 |
| L4 | Open weights, restricted terms | Large 4 and Mistral 5 |
| L5 | Source available | Nothing |
| L6 | Proprietary | API, Vibe plans and OCR 4.1 |

In class, Mistral 3 appears as L3 [14], which is still correct for that family. Classifying Large 4 and Mistral 5 as L4 is our own judgement. The table refers to the current models listed above.
