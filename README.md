# The Box V.1.1 — Interactive Motion Prototype

Standalone web-based engineering rehearsal prototype and Gate 1 specification package for **The Box V.1.1** — a portless, local-first EMR slate with dual-durometer Oxblood/Obsidian armor, non-capacitive `HZ_1`–`HZ_8` haptics, Yocto/Buildroot + Wayland `SHOWER_LOCK`, and atomic `box_vault/` storage.

> **Status:** Hypothesis — Unverified. Gate 1 bench validation is required prior to 2-shot tooling capex. Sweep readouts inside Slide 2 are illustrative heuristics, not measured bench data.

## Live Demo

- **Interactive Prototype (GitHub Pages):** `https://thebackporch.github.io/the-box-v1-1/`
- **Direct file:** [`index.html`](index.html) / [`the_box_v1_1_motion_prototype.html`](the_box_v1_1_motion_prototype.html) *(zero external dependencies — works offline in any modern browser)*

## What's Inside the 5 Interactive Slides

Use the top navigation bar, `←`/`→` arrow keys, or number keys `1`–`5`.

1. **Thesis & Envelope** — 3D-tilting inline SVG slate preview with **Front (`EMR + HZ_1–4`) / Rear (`D1–D5 + Halbach`)** flip, animated stylus hover pulse, live `SHOWER_LOCK` indicator synced from Slide 3, and kernel-to-filesystem stack overview.
2. **Exploded CAD & Ferrite Sweep** — Isometric layered SVG Z-stack with explode presets (`0%`, `45%`, `100%`), clickable layer notes, **sintered ferrite thickness (`0.3–1.0 mm`)** and **Z-gap** sliders, a **Qi2 MPP Ring** toggle, and an illustrative edge-warp curve compared against Gate 1 targets.
3. **Rear Dock Pinout, Wet-Gate & `SHOWER_LOCK`** — Live **`HALL_DOCK_DET` AND `DOCK_SENSE`** logic gate controlling `DOCK_VBUS`, soap-film overlay on flush Au/Rh pads `D1`–`D5`, scenario presets (`Normal Dock`, `Soap-Film Fault (Arm B)`, `Shower Spray`, `Undocked Float (Arm A)`), interactive `HZ_1`–`HZ_4` bezel buttons, animated I²C `HAP_SDA`/`HAP_SCL` pulse trace, and event log.
4. **Atomic `box_vault/` Durability Choreography** — Step-by-step and Auto-Play POSIX commit sequence (`write(tmp_fd)` → `fsync(tmp_fd)` → `rename(tmp, vault)` → `fsync(dir_fd)` → `syncfs()`), side-by-side `/staging` vs. `box_vault/` view, and fault injection (`Undock / HALL Drop`, `Thermal Trip`, `Power Loss`) demonstrating why `fsync(dir_fd)` must follow `rename()`.
5. **Gate 1 Matrix & Escalation Engine** — Interactive Pass/Fail toggles for Arms A/B/C (`Data-Pad Fail` vs. `Power/Gate Fail`), dynamic Go / Hold / Escalate banner (`5-pad → 3-pad → Qi2`), highlighted trade-off matrix, and one-click Markdown summary copy.

## Repository Layout

```text
.
├── index.html                           # GitHub Pages entry (matches standalone prototype)
├── the_box_v1_1_motion_prototype.html   # Standalone interactive motion prototype
├── docs/
│   ├── box_v1_1_master.md               # V.1.1 engineering spec & pitch master
│   └── box_v1_1_cli_notes.md            # Gate 1 CLI quick-reference notes
├── .gitignore
└── README.md
```

## Documentation

- [`docs/box_v1_1_master.md`](docs/box_v1_1_master.md) — Full V.1.1 engineering spec, pinout baseline, Kconfig/Wayland/udev architecture, power/sync trade-offs, and 6-slide pitch outline.
- [`docs/box_v1_1_cli_notes.md`](docs/box_v1_1_cli_notes.md) — Concise Gate 1 pass/fail bench criteria, pinout clarifications, and escalation rules.

## Run Locally

No build step required. Open `index.html` directly, or serve locally:

```bash
python3 -m http.server 8765 --bind 127.0.0.1
```

Then visit `http://127.0.0.1:8765/`.
