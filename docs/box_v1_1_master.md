# THE BOX — V.1.1 ENGINEERING SPEC & PITCH MASTER

- **Status:** Hypothesis — Unverified (Gate 1 bench validation required prior to 2-shot tooling)
- **Aesthetics:** Dual-durometer 2-shot bumper ("Oxblood" outer armor, "Obsidian" inner gasket), Note-era rounded corners, bezel margin for palm rejection & gasket compression.
- **OS / Storage:** Embedded Linux (Yocto/Buildroot) + Wayland compositor + local-first `box_vault/`.

---

## 1. Gate 1 Bench Test Pass / Fail Criteria

*Numeric targets below are unverified Gate 1 starting hypotheses designed for binary pass/fail sign-off.*

- **EMR + Halbach Linearity & SNR**
  - **Test:** 10×10 active-area grid (explicitly covering magnet edges) with passive stylus at 0° and 30–45° tilt; sweep X/Y linearity, pressure, and SNR with/without magnets while varying sintered ferrite backing (0.3–1.0 mm) and Z-gap. *(If evaluating Qi2 MPP, include its ring magnet in the same sweep.)*
  - **Pass:** Max positional delta ≤ ±0.5 mm center / ≤ ±1.0 mm perimeter vs. no-magnet baseline; SNR drop ≤ 3 dB; RMS jitter ≤ 0.2 mm; hover-height shift ≤ 10%; zero dead zones, stroke dropouts, or false pen-down events.
  - **Fail:** Eddy-current hook/wave distortion near magnet poles, coil Q-shift collapse, hover dropouts, tilt offset > 2°, uncorrectable edge warp, or SNR drop > 3 dB.
  - **Mitigation:** Increase Z-gap, thicken ferrite backing, swap Ni-Cu-Ni plating for epoxy/parylene-coated magnets, or move Halbach array outside active digitizer perimeter.
- **Hot-Shower Steam & Thermal ΔP**
  - **Test:** 50 cycles of 50 °C / ≥95% RH steam + soap-surfactant mist (20 min) → 15 °C cool-down (15 min) with internal RH/temp/ΔP logging inside bench clamshell (SLS/cast-elastomer bumper stand-in); compare ePTFE oleophobic/hydrophobic vent vs. full ΔP-rated potting.
  - **Pass:** Zero visible free condensation on display/EMR/PCB stack; peak internal ΔRH ≤ +10% above baseline and recovers to ≤ +3% after 24 h dry rest; no seal lift, vent occlusion, adhesive lift, or elastomer swelling; 0 false triggers on `HZ_1`–`HZ_4` per 10 min active spray.
  - **Fail:** Moisture ingress/fogging, progressive cycle-over-cycle RH climb (vacuum pumping), thermal shutdowns during charge/draw, gasket delamination, or spray-induced haptic actuation.
  - **Mitigation:** Add/upgrade oleophobic/hydrophobic ePTFE pressure-equalization vent or move to full ΔP-rated potting; re-verify skirt compression ratio.
- **Wet Dock Corrosion & Isolation**
  - **Test:** 48-hour exposure of `D1`–`D5` in 45 °C hard/mineral water + 1% surfactant across two arms:
    - **Arm A (Unbiased / Floating Wet):** `HALL_DOCK_DET` inactive, `D1`–`D5` isolated/high-Z.
    - **Arm B (Fault Injection / Biased Gate Check):** Bridge pads with soap film while toggling dock proximity.
  - **Pass:**
    - Arm A: leakage < 1 µA across any pad pair; Δcontact resistance ≤ +50 mΩ after rinse/dry; zero pitting, dendrites, meniscus film buildup, or discoloration under 20× inspection.
    - Arm B: `DOCK_VBUS` stays 0 V (load switch open) until **both** `HALL_DOCK_DET` asserts **and** `DOCK_SENSE` clears dry-impedance threshold; `DOCK_DATA_P`/`DOCK_DATA_N` enumerate cleanly once dry.
  - **Fail:** Electrolytic pitting, salt dendrites, leakage current ≥ 1 µA, any transient `DOCK_VBUS` energization across a wet bridge, or contact/enumeration failure.
  - **Mitigation:** Tighten dry-check threshold, widen pad pitch/drain channels, upgrade plating (thick Au/Rh), or cut over to Qi/Qi2 + wireless sync.

---

## 2. Pinout & Signal Baseline (Hypothesis)

### Haptic & Control Zones (`HZ_1`–`HZ_8`, non-capacitive)
- `HZ_1` (`Z1_UNDO_IN`): 3.3 V GPIO/ADC; active only if `!SHOWER_LOCK`; Undo tap/force.
- `HZ_2` (`Z2_BRUSH_IN`): 3.3 V GPIO/ADC; active only if `!SHOWER_LOCK`; Brush step/cycle.
- `HZ_3` (`Z3_ERASER_IN`): 3.3 V GPIO/ADC; active only if `!SHOWER_LOCK`; Eraser hold/toggle.
- `HZ_4` (`Z4_LOCK_IN`): 3.3 V IRQ (wake); always live (long-press); Wayland `SHOWER_LOCK` input grab.
- `HZ_5–6` (`HAP_SDA`/`HAP_SCL`): 3.3 V I²C bus to haptic driver IC(s) (addresses/mux for 4 independent LRA/piezo zones); sleep in low-power. *(Note: switching to direct PWM would require 4 separate pins or an external mux.)*
- `HZ_7–8` (`HZ_VDD`/`HZ_GND`): 3.3 V / 0 V; gated in sleep.

### Flush Rear Dock (`D1`–`D5` + Internal Hall Gate)
*(`D3`/`D4` renamed from `DP`/`DN` to `DOCK_DATA_P`/`DOCK_DATA_N` to avoid DisplayPort confusion.)*
- `D1` (`DOCK_VBUS`): 5–9 V load-switched; **0 V / high-Z when wet/undocked**.
- `D2` (`DOCK_GND`): 0 V return; isolated/drain-channeled.
- `D3` (`DOCK_DATA_P`): ESD-clamped **USB 2.0 `D+` (primary; requires differential routing + gadget config) or UART TX fallback** *(TBD pending BOM)*; high-Z when undocked.
- `D4` (`DOCK_DATA_N`): ESD-clamped **USB 2.0 `D-` (primary; requires differential routing + gadget config) or UART RX fallback** *(TBD pending BOM)*; high-Z when undocked.
- `D5` (`DOCK_SENSE`): Analog/1-Wire ID + wet-short dry-impedance check.
- **Internal (`HALL_DOCK_DET`):** 1.8/3.3 V open-drain wake & safety gate (zero exposed voltage).

---

## 3. Embedded Linux, Wayland & `box_vault/` Notes

- **Kconfig (Yocto / Buildroot):** Enable `CONFIG_INPUT_EVDEV`, `CONFIG_KEYBOARD_GPIO`/`CONFIG_INPUT_GPIO_KEYS` (`HZ_4`/`Z4_LOCK_IN`, `HALL_DOCK_DET`), `CONFIG_I2C_CHARDEV` (`HZ_5`/`HZ_6` `HAP_SDA`/`HAP_SCL`), `CONFIG_EXT4_FS` (or `F2FS_FS`/`BTRFS_FS`) with journaling + barriers, and `CONFIG_WATCHDOG`. Enable `CONFIG_USB_GADGET` + `CONFIG_USB_CONFIGFS`/`CONFIG_USB_F_FS` only if retaining 5-pad USB 2.0 `DOCK_DATA_P`/`DOCK_DATA_N`. Disable unused bare capacitive touch drivers (`CONFIG_INPUT_TOUCHSCREEN` subclasses) below userspace.
- **`SHOWER_LOCK`:** Enforce modal lock inside the **Wayland compositor** (not client apps): `HZ_4` long-press drops/consumes `HZ_1`–`HZ_3` events (and optional EMR gate), renders a clear lock indicator, and triggers a distinct `HAP_SDA`/`HAP_SCL` pulse.
- **udev Isolation:** Tag `HALL_DOCK_DET` and `DOCK_DATA_P`/`DOCK_DATA_N` events (`TAG+="box_dock"`) to notify a single privileged dock daemon—never enable `DOCK_VBUS` straight from udev (daemon must verify `HALL_DOCK_DET` active **and** `DOCK_SENSE` dry-impedance pass first).
- **`box_vault/` Durability:** **Temp-file write on same FS → `fsync(tmp_fd)` → atomic `rename()` → `fsync(dir_fd)`.** *(POSIX requires `fsync(dir_fd)` **after** `rename()` to persist the directory entry.)* On undock/remove or thermal-trip udev event, halt sync writers, abort uncommitted temps, and call `syncfs()`.
- **Bench Substitutions (Pre-Tooling):** SLS/PETG rigid frame + cast silicone skirt (or TPU 95A + O-ring), COTS N52 blocks in 3D-printed jig + ferrite sheet, salvaged/eval passive EMR in CNC/acrylic clamshell, tethered SoM carrier outside steam box, ENIG PCB test pads + waterproof pogo carrier.

---

## 4. Power & Sync Trade-Off

| Approach | Wins | Hard Cost |
| :--- | :--- | :--- |
| **Qi / Qi2 + Wireless Sync** | Zero exposed metal/pitting risk; cleaner bumper seal. | Higher thermal load inside sealed steam chassis, slower/higher-power bulk `box_vault/` sync, extra BOM/Z-height. **Qi2 (MPP) note:** adds its own alignment ring magnet that directly overlaps with the Halbach array and EMR ferrite sweep—must be tested together in Gate 1. |
| **3-Pad / 5-Pad Flush Dock** (`D1`–`D5`) | Cooler, higher-efficiency charging; zero Qi/Qi2 coil near EMR plane; faster wired `box_vault/` sync (5-pad) & simpler bench bring-up. | Strict `HALL_DOCK_DET` + `DOCK_SENSE` gating, drain geometry, and corrosion-resistant plating liability on exposed pads. |

**Gate 1 rule:** Keep **5-pad** (`D1`–`D5`) only if Arms A/B pass; fall back to **3-pad** (`VBUS`/`GND`/`SENSE` + wireless sync) first to drop `DOCK_DATA_P`/`DOCK_DATA_N` exposure; adopt **Qi / Qi2 (MPP) + wireless** only if exposed power pads fail corrosion or dry-check safety.

---

## 5. 6-Slide Pitch Deck Outline (V.1.1)

1. **Title & Thesis:** Portless, local-first Oxblood/Obsidian EMR slate.
2. **Differentiators:** `box_vault/` sovereignty + de-risked wet/dock architecture.
3. **Hardware Hypotheses:** EMR, non-capacitive `HZ_1`–`HZ_8`, Halbach (or Halbach + Qi2 MPP trade study), gated `D1`–`D5`.
4. **Software Foundation:** Yocto/Buildroot, Wayland `SHOWER_LOCK`, atomic `fsync` vault (`write → fsync(file) → rename → fsync(dir)`).
5. **Bench-to-Tooling Gate:** Numeric Gate 1 pass/fail criteria before 2-shot capex.
6. **Roadmap & Ask:** Gate 1 sign-off → EVT bench → pilot dock & vault milestones.
