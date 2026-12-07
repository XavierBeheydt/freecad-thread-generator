---
name: macro-test
description: Build every part of the thread macro headless with freecadcmd and check that the shapes are valid. Use after changing the macro.
---

# Macro test

Needs FreeCAD (`freecadcmd`, called `FreeCADCmd` on some installs) on the
machine; a cloud session without it says so instead of skipping the step.

From the repo root, build each hand with all its parts and check the shapes.
`freecadcmd -c` does not run multi-line code (it prints "File format not
supported" and exits 0, a false pass), so the test goes through a file:

```bash
test=$(mktemp --suffix=.py)
cat > "$test" <<'PY'
TWO_WAY_DEFINE_ONLY = True
exec(open("TwoWayThread.FCMacro").read())
for hand in HANDS:
    for body in generate(hand=hand):
        s = body.Shape
        assert not s.isNull() and s.isValid() and s.Volume > 0, (hand, body.Name)
        print(hand, body.Name, round(s.Volume, 1))
print("OK")
PY
freecadcmd "$test"; rm "$test"
```

It passes when it prints `OK`. When a change touches one option (grip type,
closed nut…), also build that option with `generate(values={...})`.

For the STL script: `uv run scripts/two-way-thread.py --out /tmp/thread`
must write the screw and both nuts without error.

Geometry and fit are then checked by the user in FreeCAD, and by a test print
when the fit changes.
