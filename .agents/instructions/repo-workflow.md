# Repository workflow

Read this before any git operation.

## Branches

Work happens directly on `main`. No pull requests, no branch protections,
no CI. Never force push `main`.

## Commits

- Follow Conventional Commits:
  <https://www.conventionalcommits.org/en/v1.0.0/>. Format:
  `type(scope): description`. The scope is the area touched (`macro`,
  `script`, `readme`, `agents`…).
- Keep commits small and atomic: one coherent change, no unrelated work
  mixed in.
- Commit a step only after the user has reviewed it.
- An agent may co-sign its commits with its own name and the model used,
  e.g. `Co-Authored-By: <agent> <model> <<email>>` as a commit trailer. If
  the user opposes it, don't.

## Releases

None for now: the macro is installed from a clone of `main`. Tags and the
Addon Manager come with the workbench (see the README roadmap).
