---
title: "7. How to contribute to Mistral"
description: "Case study on Mistral AI"
published: true
date: 2026-12-31T12:00:00.000Z
tags: mistral, free-software
editor: markdown
dateCreated: 2026-12-31T12:00:00.000Z
---

## With code

- **mistral-common** accepts pull requests, preferably after opening an issue.
- **cookbook** accepts examples in `.md` or `.ipynb`.
- **platform-docs-public** takes documentation improvements.

## With reports and ideas

- **mistral-vibe** rejects pull requests but asks for bug reports and proposals in Issues.
- **client-python** is generated code: it only takes issues.

The web documentation guide invites pull requests to client-python, but the repository's CONTRIBUTING file says they are not accepted. The repository prevails.

## With the community

- Answering questions on Discord and publishing tutorials.
- Ambassador programme: open all year, requires experience and a six-month commitment in exchange for API credits [9].

## A first contribution to mistral-common

1. Find or open an issue and explain the problem before writing code.
2. Set up the environment: Python 3.11 or later and `uv`.
3. Make the change with types, Google-style docstrings and tests.
4. Pass the checks (the same ones as continuous integration).
5. Open the pull request, explaining what changes and why, using the template.

```bash
uv venv
source .venv/bin/activate
uv sync --frozen --all-extras --group dev
uv run ruff check .
uv run ruff format --check .
uv run mypy src
uv run pytest
```

Source: CONTRIBUTING.md of mistral-common [12]. It also accepts contributions made with AI agents if they follow the AGENTS.md file. We have not submitted any contribution: we describe the documented process.
