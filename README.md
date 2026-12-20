# mocap-previz

Script → shot list → **3D blocking in Blender** → **layered SVG storyboard**.
Part of the workhorse (pre-production → production) of
[Mocap Studio](https://github.com/rafaelchiafarelli/mocap-studio). No
AI-generated images: AI may only write the text (specs) that the 3D scene is
built from, and every output stays editable.

**Status (2026-12-20):** the second line of Mocap Studio, after the
writer. The first test that gave results is `yara/` (2026-12-20, merged
into `dev` as a milestone): a Blender scene built by script, rendered and
inked by a script, and a draft comic page; its open points are in
`yara/README.md`. It is film material with renders in git, against the
rules below: to be moved to its film root when the storyboard work is
planned. Earlier findings, two spikes and the proposed architecture are in
[`docs/exploration/script-to-previz/`](docs/exploration/script-to-previz/README.md);
the [`validation`](initiatives/validation/validation.md) initiative is
planned and not started.

## Rules

- Python 3.12 (stack in `mocap-studio/DEPENDENCIES.md`); Blender 5.2.2. The
  Blender-coupled code (Line Art bake + reading stroke points) stays in one
  adapter module; everything else is pure Python.
- Talks to other repositories only through **`mocap-contracts`** messages
  (`.harpia`) and the film root layout. No code from another `mocap-*`
  repository is imported.
- Holds nothing film-specific: tests use neutral fixtures. Inputs and outputs
  live in the **film root**, never here.
- Planning and branches: the `mocap-workflow` skill in
  `.claude/skills/mocap-workflow/` and [`initiatives/`](initiatives/README.md).

## Layout

| Path | What |
|---|---|
| `docs/exploration/script-to-previz/` | exploration record and spikes (`lineart_svg_spike.py`, Fountain parser probes) |
| `initiatives/` | initiatives → epics → tasks |
| `third_party/mocap-contracts/` | submodule, pinned to `v0.8.0` (fixtures and `.harpia` sources; code comes from the pinned pip package once there is code) |

```bash
git clone --recurse-submodules git@github.com:rafaelchiafarelli/mocap-previz.git
```
