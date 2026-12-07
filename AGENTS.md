# AI Agents Instructions

A small FreeCAD macro project: `TwoWayThread.FCMacro` builds parametric
two-way (crossed RH + LH), right-hand or left-hand multi-start screws and
nuts as native PartDesign Bodies driven by one spreadsheet, and
`scripts/two-way-thread.py` writes the same parts as STL without FreeCAD.
See [README.md](README.md).

## The Eleven Commandments

For every agent, on every task:

1. Thou shalt state thy assumptions, and ask when unsure.
2. Thou shalt present every interpretation of a request, and never pick one
   silently.
3. Thou shalt propose the simpler solution when one exists, even against the
   user's idea.
4. Thou shalt stop and ask when something is unclear, saying exactly what.
5. Thou shalt do only what is asked: no hidden feature, no extra option,
   parameter or flexibility.
6. Thou shalt not handle errors that cannot happen.
7. Thou shalt be concise and compact, in writing and in code, without
   repetition, and rewrite in 50 lines what thou wrote in 200.
8. Thou shalt let the code explain itself, without an avalanche of comments.
9. Thou shalt follow the coding rules strictly. Where none exists, thou shalt
   neither invent one nor mix styles, but ask, and the rule gets added to
   `.agents/`.
10. Thou shalt not touch code next to the change, nor refactor working code,
    unless that is the request.
11. Thou shalt stay agnostic: nothing specific to a person or a machine
    (name, email, path, host) is hardcoded.

## Language

English is the language of the repo: code, comments, identifiers, docs and
commits. Interactive exchanges with the user use the user's language.

## Repository Workflow

Commits, directly on `main`: read
[repo-workflow.md](.agents/instructions/repo-workflow.md) before any git
operation.

## Repository Layout

Where files live: read
[repo-layout.md](.agents/instructions/repo-layout.md) before creating a file
or a directory.

## Coding Workflow

Every code change follows the same loop; a task is done only when one pass
goes through with everything green:

1. Read the [Python style guide](.agents/instructions/style/python.md).
2. Code the feature or the fix, following the guide.
3. Format and lint with the [python-format](.agents/skills/python-format/SKILL.md)
   and [python-lint](.agents/skills/python-lint/SKILL.md) skills.
4. Test with the [macro-test](.agents/skills/macro-test/SKILL.md) skill: the
   parts must build and be valid shapes. There is no type-check.
5. If any step fails, fix and restart from step 2; otherwise, move on.

A change to the geometry is checked by the user in FreeCAD, and by a test
print when it changes the fit, before it is committed.

## Geometry rules

- Native PartDesign only: features in a Body, no Part booleans, no meshes.
- Every dimension is an expression bound to the parameter sheet; a new
  dimension is a new sheet row (alias, default, note) and, if the user should
  set it, a field in the dialog.
- The macro stays one self-contained file, installable by linking or copying
  it into the FreeCAD macro folder.
- User-visible changes bump `__Version__` and `__Date__` in the macro header.

## Header Comment

Every source or config file starts with a header comment, in the file's
comment syntax and after the shebang if there is one. Docs and Markdown,
generated files and files that can't hold comments have none.

- `Copyright (c) <year> Beheydt.DEV <xavier.beheydt@gmail.com>` then
  `SPDX-License-Identifier: LGPL-2.1-or-later` (see [LICENSE](LICENSE)).
- Then, if useful, a `Doc:` line linking the documentation of the format or
  the tool the file configures.
- `<year>` is the current year.

## Third-party models

No file or geometry from someone else's model goes in this repo. GVC's
[Two-way screw](https://www.printables.com/model/51932-two-way-screw)
(CC BY-NC-SA 4.0) is credited in the README as inspiration only.

## Skills

Procedures live in `.agents/skills/<name>/SKILL.md`; use the matching one
instead of improvising the command:

- [python-format](.agents/skills/python-format/SKILL.md): format with ruff.
- [python-lint](.agents/skills/python-lint/SKILL.md): lint with ruff.
- [macro-test](.agents/skills/macro-test/SKILL.md): build every part
  headless with `freecadcmd` and check the shapes.

A new recurring procedure adds its skill and is listed here in the same
change.
