---
title: "5. Development infrastructure"
description: "Case study on Mistral AI"
published: true
date: 2026-12-31T12:00:00.000Z
tags: mistral, free-software
editor: markdown
dateCreated: 2026-12-31T12:00:00.000Z
---

| Need | Tool |
|---|---|
| Repository (forge) | GitHub, `mistralai` organisation; weights on Hugging Face |
| Version control | Git |
| Bugs and proposals | GitHub Issues, with templates |
| Continuous integration | GitHub Actions: Ruff, mypy or Pyright, and pytest |
| Communication | Discord, Reddit (r/MistralAI), X, LinkedIn and YouTube |

## Documentation

- **Where to look it up:** <https://docs.mistral.ai/> and each repository's README and CONTRIBUTING files.
- **Formats:** input in Markdown (and docstrings in the code); output as a website.
- **Tools:** mistral-common generates its documentation from the code.

## Programming languages

Mainly Python. Mistral Vibe also has a large part written in Rust.

Source: repositories cloned on 31 December 2026 [12].
