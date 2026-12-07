# Python style

Applies to every Python file in the repo: `*.py` and `*.FCMacro`.

- `ruff.toml` is the single config file: `line-length = 100`,
  `target-version = "py311"`, rules `E`, `F`, `I`, `UP`, `B`, and
  `*.FCMacro` included.
- Python 3.11 or later; use native syntax: `list[str]`, `dict[str, int]`,
  `X | None`. No `from __future__ import annotations`, no `typing.List` /
  `Optional`.
- Four spaces for indentation, lines up to 100 characters.
- The layout is the one `ruff format` produces.
- In a module, the constants come first, then the helper functions, then the
  functions that build parts, then the entry points.
- `_name` is module-private.
- The body of an `if`, `for` or `while` goes on its own line (PEP 8). A
  simple loop that builds a list, a set or a dict is a comprehension.
- Simple conditional assignment is a ternary, not an `if`/`else` block.
- A comment says only what the code can't, such as a FreeCAD quirk worked
  around. Docstrings are added on need: for a public function of the macro
  API (`generate`, `add_pair`…) or one whose use the name and signature
  don't tell.
- FreeCAD imports (`FreeCAD as App`, `Part`, `Sketcher`, PySide) are made at
  the top of the macro; GUI-only imports (PySide) inside the dialog code, so
  the macro also runs headless in `freecadcmd`.
- The STL script needs only the standard library and numpy, declared in its
  inline script metadata (PEP 723) for `uv run`.
