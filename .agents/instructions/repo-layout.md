# Repository layout

Where things live. Read this before creating a file or a directory; if
nothing fits, ask instead of adding a top-level directory.

| Path                         | Content                                                        |
| ---------------------------- | -------------------------------------------------------------- |
| `TwoWayThread.FCMacro`       | The FreeCAD macro: one self-contained file                     |
| `scripts/two-way-thread.py`  | Standalone STL generator (numpy, `uv run`)                     |
| `images/`                    | Renders, screenshots and print photos (PNG) for the README     |
| `.agents/instructions/`      | Agent instructions, style guides in `style/`                   |
| `.agents/skills/`            | Skills, one directory per skill                                |
| `.claude/skills`             | Link to `.agents/skills`, so Claude Code finds the same skills |
| `.worktrees/`                | Git worktrees, ignored by git (see `repo-workflow.md`)         |

Root files: `.editorconfig`, `.gitattributes`, `.gitignore`, `AGENTS.md`,
`LICENSE`, `README.md`, `ruff.toml`. `exports/`, the default output of the
STL script, is ignored by git.

## Rules

- File names are kebab-case and descriptive (`two-way-m12-screw-front.png`,
  not `IMG_1234.png`), except FreeCAD macros, which are CamelCase
  (`TwoWayThread.FCMacro`) as FreeCAD lists them.
- A new binary file type (mesh, CAD or image format) is declared `binary`
  in `.gitattributes` in the same change.
- A new directory or a new kind of file updates this page in the same
  change.
- The future workbench (`package.xml`, `InitGui.py`…) will need its own
  layout: plan it with the user before adding it.
