# thermoforming-dfm

[Русский](README.ru.md)

An agent skill for **vacuum forming / thermoforming design review**: draft, radii, depth
limits, wall thickness, venting, nesting on the blank — measured from a mesh, compared
against rules that carry their sources with them.

Open DFM skills cover sheet metal, CNC machining, injection moulding and 3D printing.
Thermoforming is missing from all of them, even though it is how most large, thin,
low-volume plastic housings are actually made. This fills that gap.

## What it does

```bash
python3 skills/thermoforming-dfm/scripts/vf_tool.py measure part.stl --pull z --t 3 --blow-share 0.5
```

- **Wall thickness by Illig's law** `s = t * F1/F2` — fed by the free sheet, not by the
  part's footprint, so the answer depends on how the blank is laid out. The covered area
  in F2 is measured, not assumed: the faces a ray along the pull can leave, which gives
  the same answer for a closed solid and for a shell. The widespread
  "part area / footprint" shortcut is off by a factor of two on real parts.
- **Thickness profile along the height**, with the thinnest spot located: material is
  laid out along the sheet's geodesic path from the first point of contact, an idea
  borrowed from kinematic draping of composites.
- **Pre-blown bubble as a number**: areal pre-stretch `1 + (h/R)^2` and its share of the
  total draw. The input is a height in millimetres, or the share of the draw it should
  take — never seconds, because the same second grows a different bubble on every
  machine. With a bubble, contact starts at a point and rolls outward, which is why
  the profile flattens.
- **Required radius by local draw**, not one radius for the whole part, with the tightest
  spot reported.
- **Depth limit set by the method**: 0.25 for a bare male tool, 0.5 with a bubble, 1 with
  a plug assist.
- **Nesting on the blank**: parts per sheet with and without divider bars, the wall that
  follows from each layout, and a warning when the mould sits more than 1 H from the
  frame — too much spare sheet is the first cause of webbing. `--window` models a
  reducing window and shows what it costs in wall thickness.
- **Two guards before the numbers**: a units check that fires when the part is under
  20 mm or over 2.5 m across — usually a file exported in centimetres — and a plain
  "does not fit the blank" answer instead of an empty wall block.
- **Depth limit by method**: bare male tool 0.25, with a pre-blown bubble 0.5, plug assist
  1.0, taken over the mould height rather than the part's.
- **Three points to measure on the first formed part**, with expected values — the loop
  that turns the estimate into a calibrated calculation.

- **Zero draft separated from tessellation.** A straight wall reads zero draft over a run;
  a fillet merely passing through vertical is zero only along a line, and its facets are
  reported apart as a tangent band — that scales with mesh density and is not a defect.
- **Draft split by which way the wall leans.** Wall that overhangs locks the part onto a
  male tool no matter how smooth it is — a release failure, and the one a magnitude-only
  draft check misses. Plus undercuts and projected area measured in the same pass: facets on fillets
  tangent to the pull are reported apart from real vertical walls, undercuts come from
  counting how often a line along the pull crosses the solid — reported per zone, with
  where it is and how far it overhangs, and a fix from strip-off to a loose insert — and
  the vacuum force on the mould base follows from the projected area.

Nothing else is required to run it, and the built-in numbers are always the primary
answer — the same part measures the same on every machine. If
[text-to-cad](https://github.com/earthtojake/text-to-cad) happens to be installed, it runs
as a silent cross-check that speaks only when the two disagree: version 0.11 and later
through its `cad` command on the part's STEP (`--step part.step`, it judges moulding on
exact geometry only), older versions through `mold_tool.py` of its `dfm` skill on the
mesh. On a test cup the projected areas agree within 0.2 %.

## Example

A 200 x 200 x 60 box, 3 mm ABS, 500 x 500 blank, a 37.5 mm bubble:

```
depth_to_width   0.375           limit for this method 0.5 — ok
parts per blank  1               F1 202 500 mm2, F2 250 500 mm2
draped area      88 000 mm2      what the sheet actually covers, measured
average wall     2.43 mm         band 1.70 … 3.15
bubble           37.5 mm         pre-stretch 1.03, 13 % of the total draw
profile          2.55 mm on top  →  2.29 mm at the base
thinnest         2.01 mm         at a bottom corner
vacuum force     358 kgf         projected area x 9000 kgf/m2
zero draft       48 000 mm2      the box has vertical walls — draft them
webbing          warning         mould sits 2.7 H from the frame: too much spare sheet
```

Then measure three points on the first formed part and the estimate stops being an
estimate.

## Install

This repository is an **agent skill** (`skills/thermoforming-dfm/`) wrapped in a plugin
manifest so it can be installed in one line.

As a Claude Code plugin:

```
/plugin marketplace add evgeniyzakharow-design/thermoforming-dfm
/plugin install thermoforming-dfm
```

Or as a plain skill — copy `skills/thermoforming-dfm/` into `.claude/skills/` of your
project. Nothing in the skill depends on the plugin wrapper.

```bash
pip install -r skills/thermoforming-dfm/requirements.txt
python3 skills/thermoforming-dfm/scripts/vf_tool.py selftest
```

Python 3.11+, `trimesh`, `numpy`, `scipy` (`lxml` for .3mf). Export STEP to STL first.

## Using it on a real machine

The skill is deliberately machine-agnostic: it knows the process, not your shop. Blank
size, clamped rim, divider bar, method and sheet thickness come from you — the tool
defaults what it can and lists every default in the report's `assumptions`, and it
refuses to guess the sheet thickness at all, because every wall number scales with it.

If you use it in production, the pattern that works is a **thin machine layer of your
own** next to this skill: a second skill that carries your constants (blank, clamp, bar,
method, bubble rate), your material and the paths to your own process documents, and
calls this one for every measurement. Two things make that layer stay honest:

- **Quote, do not copy.** Numbers in your layer should be citations of `rules.md` with
  the section named, not a second copy of them. A copied limit drifts from its original
  in silence, and nobody finds out until a part is wrong.
- **One implementation of each measurement.** If your layer needs a number the tool does
  not produce, add it here rather than writing a parallel script; two implementations of
  draft or undercuts disagree eventually, and then neither is trusted.

## What is here

| File | What |
|---|---|
| `skills/thermoforming-dfm/SKILL.md` | the review procedure the agent follows |
| `skills/thermoforming-dfm/references/rules.md` | the rules, with the reasoning and the source behind every number |
| `skills/thermoforming-dfm/references/print-to-forming.md` | turning a 3D-printed design into a formable one: substitutions table and order of work |
| `skills/thermoforming-dfm/references/measurement-sheet.md` | one page for the shop floor: what to measure on a formed part and what to report |
| `skills/thermoforming-dfm/scripts/vf_tool.py` | the measurement tool, with a self-test |

## Honesty about limits

The thickness profile is **geometric**. Material stops flowing where it touches, and how
much depends on friction and thermal freezing — one calibration knob stands in for both,
because instrumented experiments could not separate them either. Bubble height is
`rate x time` with a machine-specific rate. Both are calibrated by measuring a real part;
that is what the measurement sheet is for. Until then: trust the shape of the profile and
where the thin spot is, not the second decimal.

## Sources

Rules are compiled from Illig/Schwarzmann, Formech's guide and technical newsletters,
Sheryshev, Arla Plast, SPE Thermoforming Quarterly, published measurements
(Karabeyoglu et al. 2017), a doctoral study of plug-assisted forming (Erner, Ecole des
Mines de Paris, 2005), the foundry pattern standard GOST 3212-92, and design guides from
injection moulding and composite tooling for cross-checks. Numbers are cited; no source
text is reproduced.

## Licence

MIT.
