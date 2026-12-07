# FreeCAD Thread Generator

Parametric FreeCAD macro that builds **two-way screws** (a right-hand and a
left-hand multi-start thread crossed on the same shank) and matching knurled
nuts, plus a standalone Python script that writes the same parts as STL.

A nut of either hand runs on a two-way screw: on a part held by two screws,
the right nut and the left nut both tighten turning the same way.

![Two-way M12 test screw](images/two-way-m12-screw-front.png)

## Features

- **Native PartDesign geometry**: the screw is a cylinder cut by a right-hand
  *and* a left-hand multi-start `SubtractiveHelix` groove; nuts are a
  single-hand helix of the same profile, offset by the print clearance. No
  mesh, no Part booleans: the result stays an editable PartDesign Body.
- **Fully parametric**: every dimension lives in one spreadsheet
  (`TwoWayParams`) and every sketch is constrained by expressions bound to
  it. Edit a value, recompute.
- **Thread hand**: two-way (RH + LH crossed), right-hand only, or left-hand
  only.
- **Any multi-start V thread**: diameter, pitch, starts, depth, flank angle.
- **Nuts**: through or closed (cap nut), with a grip type: smooth, knurl,
  hex or lobes; outer chamfer and thread countersink.
- **Dialog**: pick the hand and the parts, edit the defaults in tabs
  (Thread, Screw, Nut, Grip, Advanced).
- **Python API**: `generate(...)` without the dialog, `add_pair(doc, x0, ...)`
  to drop a mirrored screw + RH/LH nut pair into an existing model.

Defaults: M12, 6 starts, pitch 10/6 mm (lead 10 mm), depth 1.4 mm, 0.3 mm
radial clearance. An M12 test kit with these values, printed on a Prusa
Core One+, runs freely in both directions.

## Install (macro)

Requires FreeCAD 1.0 or later.

Clone the repository and link the macro into your FreeCAD macro folder, so
`git pull` updates it:

```bash
git clone https://github.com/XavierBeheydt/freecad-thread-generator.git
ln -sf "$PWD/freecad-thread-generator/TwoWayThread.FCMacro" \
  ~/.local/share/FreeCAD/v1-1/Macro/TwoWayThread.FCMacro
```

The macro folder depends on the FreeCAD version and OS: check
**Edit > Preferences > Python > Macro > Macro path**. Copying the file
instead of linking it works too.

## Usage

### In FreeCAD

**Macro > Macros...**, select `TwoWayThread.FCMacro`, **Execute**. Pick the
thread hand and the parts, adjust the values, **OK**. A new document is
created with one Body per part and the `TwoWayParams` sheet.

To change the parts later, edit `TwoWayParams` and recompute.

### From the Python console

```python
TWO_WAY_DEFINE_ONLY = True
exec(open("/path/to/TwoWayThread.FCMacro").read())

# new document, no dialog
generate(hand="two-way", values={"Diameter": "10 mm", "Starts": "4"})

# screw + nut pair at x = +-70.7 mm in the active document
add_pair(App.ActiveDocument, 70.7, axis_y=-12.6)
```

### Standalone STL script

`scripts/two-way-thread.py` samples the same geometry straight from its
closed-form surface and writes STL files, without FreeCAD (numpy only):

```bash
uv run scripts/two-way-thread.py --out exports/
uv run scripts/two-way-thread.py --help
```

## How it works

The two-way surface is the intersection of a right-hand and a left-hand
thread of the same pitch:

    r(theta, z) = min(f(z - s), f(z + s)),   s = lead * theta / (2 pi)

where `f` is the axial tooth profile and `lead = pitch * starts`. The two
helices cross on a checkerboard of creases, so a nut of either hand finds a
continuous flank to ride on. In FreeCAD this is simply two subtractive
helices (one `LeftHanded`) polar-patterned `Starts` times.

## Prior art

- [Fasteners workbench](https://github.com/shaise/FreeCAD_FastenersWB):
  standard fasteners (ISO, ANSI...) with modeled threads, right or left hand.
  No multi-start, no crossed thread.
- PartDesign **Hole** (modeled thread) and **Thread for Screw** tutorial:
  single-hand, single-start standard threads.
- [ThreadProfile](https://github.com/chennes/ThreadProfile): custom thread
  profiles, 2/3-start V threads, swept along a helix. No crossed thread.
- Printables two-way screws ([GVC, 51932](https://www.printables.com/model/51932-two-way-screw),
  [97994](https://www.printables.com/model/97994-two-way-threaded-screw),
  [548346](https://www.printables.com/model/548346-two-way-screw-with-dual-threaded-nut-various-sizes)):
  fixed-size STL toys, no generator.

## Credits

Inspired by the [Two-way screw](https://www.printables.com/model/51932-two-way-screw)
by GVC (CC BY-NC-SA 4.0). No file or geometry from that model is used: the
geometry here is generated from scratch.

## Roadmap

- [ ] Macro icon and Addon Manager macro listing.
- [ ] Package as a workbench (`package.xml`, `InitGui.py`, toolbar command,
      task panel instead of a modal dialog) and submit it to the Addon
      Manager.
- [ ] Bi-directional nut (runs both ways, like the two-way screw).
- [ ] Other profiles (trapezoidal, square, round).

## License

[MIT](LICENSE): free to use, modify and share, as long as the copyright notice (credit to the author) is kept.
