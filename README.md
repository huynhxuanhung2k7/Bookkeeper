# Amend

Amend is a learning project. A small-business owner enters confirmed facts about their business, and Amend shows which laws apply to it and why, each linked to the exact provision. It also watches official sources for changes.

> **Learning prototype.** All business profiles and data are synthetic. Nothing here is legal or tax advice.

## Status

Planning is done and product code has not started yet. The first piece is a rules engine in plain Python.

## Setup

Requires Python 3.13 and [uv](https://docs.astral.sh/uv/).

```bash
uv sync
uv run main.py
uv run pytest
```

## Project notes

The design, method and progress notes (`AGENTS.md`, `PROJECT_CONTEXT.md`, `PROGRESS.md`, `projects/`) are kept locally and are not tracked in this repository.
