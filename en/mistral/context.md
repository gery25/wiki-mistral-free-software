---
title: "1. Context"
description: "Case study on Mistral AI"
published: true
date: 2026-12-31T12:00:00.000Z
tags: mistral, free-software
editor: markdown
dateCreated: 2026-12-31T12:00:00.000Z
---

## Description

Mistral AI is a French company, based in Paris, that develops artificial intelligence models and the tools to use them [11]. It belongs to the open-source AI category of this activity. It releases part of its work openly (model weights and supporting software) and sells another part as a service.

- Homepage: <https://mistral.ai/>
- Documentation: <https://docs.mistral.ai/>
- Code: <https://github.com/mistralai>
- Models: <https://huggingface.co/mistralai>

## Functional requirements

These are the functions covered by its models and tools:

- Generating and understanding text (chat, summarisation, translation).
- Helping with programming, also as a terminal agent (Mistral Vibe CLI).
- Reasoning and image processing, built into Small 4.
- Text recognition in documents (OCR 4.1, API only).
- Turning text into tokens and validating requests to the models (mistral-common).
- Offering an API with Python and TypeScript clients.

## Objectives and motivations

The company's strategy combines two things: publishing weights to gain visibility and adoption, and charging for hosting, the API and contracts. It also presents itself as a European provider that lets customers deploy AI under their own control. This reading is ours, based on its offering [7][8].

## History

| Date | Milestone |
|---|---|
| April 2023 | Arthur Mensch, Guillaume Lample and Timothée Lacroix found the company in Paris |
| September 2023 | Mistral 7B, the first model, under Apache 2.0 |
| December 2023 | Mixtral 8x7B brings mixture of experts (MoE) to open weights |
| December 2025 | Mistral 3 family, from 3B to Large 3, under Apache 2.0 |
| March 2026 | Mistral Small 4, under Apache 2.0 |
| April 2026 | Medium 3.5 uses a modified MIT licence |
| May 2026 | The Le Chat assistant is renamed Vibe |
| September 2026 | €3 billion round led by Samsung, at a valuation above €21 billion |
| October 2026 | Large 4 introduces the Mistral Ecosystem Open-Weight License |
| December 2026 | Mistral 5 Nano and Flash, in preview |

Sources: [3][5][6][11].

## Current state

The project is very active.

| Component | Latest version | Note |
|---|---|---|
| Large models | Mistral Large 4 (October 2026) | Mistral 5 Nano and Flash in preview (December 2026) |
| Mistral Vibe CLI | 3.2.10 (30 December) | Coding agent |
| mistral-common | 1.13.1 | 2.0.0 is a release candidate (rc1) |
| client-python | 3.14.0 | Automatically generated code |
| mistral-inference | 1.6.0 | Archived repository |

Sources: Git tags of each repository [12] and release notes [2].
