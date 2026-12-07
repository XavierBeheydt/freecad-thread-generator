---
name: python-lint
description: Lint Python code (.py and .FCMacro) with ruff. Use before committing Python changes or when configuring ruff.
---

# Python lint

Run `uvx ruff check` from the repo root. The rules come from `ruff.toml`;
don't pass rule flags or override them. `uvx ruff check --fix` applies the
safe fixes; review them before committing.
