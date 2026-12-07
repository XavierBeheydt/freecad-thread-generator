---
name: python-format
description: Format Python code (.py and .FCMacro) with ruff. Use after editing Python files and before committing.
---

# Python format

Run `uvx ruff format` from the repo root. The settings come from
`ruff.toml`; don't pass flags that override them.

To check without writing: `uvx ruff format --check`.
