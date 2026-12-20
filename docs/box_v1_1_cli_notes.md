# The Box — V.1.1 CLI Notes

Synced with `~/box_v1_1_master.md`. Baseline assumptions (unverified hypotheses pending Gate 1 bench validation): Oxblood/Obsidian dual-durometer bumper, non-capacitive `HZ_1`–`HZ_8` haptics, `D1`–`D5` + internal `HALL_DOCK_DET` rear dock (`D3`/`D4` = `DOCK_DATA_P`/`DOCK_DATA_N`), Yocto/Buildroot + Wayland `SHOWER_LOCK`, atomic/`fsync` `box_vault/`.

---

## 1. Gate 1 Bench Test Pass/Fail Criteria

### A. EMR + Halbach Linearity & SNR (Ferrite Sweep)
- **Setup:** 10×10 active-area grid (explicitly covering magnet edges) with passive stylus at 0° and 30–45° tilt; compare bare panel vs. Halbach array across 0.3–1.0 mm sintered ferrite sheets and Z-gap steps. *(Include Qi2 MPP ring magnet in the sweep if Qi2 is evaluated.)*
- **Pass (target):** Max positional delta ≤ ±0.5 mm center / ≤ ±1.0 mm perimeter vs. no-magnet baseline; SNR drop ≤ 3 dB; RMS jitter ≤ 0.2 mm; hover-height shift ≤ 10%; zero dead zones, stroke dropouts, or false pen-down events.
- **Fail:** Eddy-current hook/wave distortion near magnet poles, coil Q-shift collapse, hover dropouts, tilt offset > 2°, uncorrectable edge warp, or SNR drop > 3 dB.
- **Mitigation:** Increase Z-gap, thicken ferrite backing, swap Ni-Cu-Ni plating for epoxy/parylene-coated magnets, or move Halbach array outside active digitizer perimeter.

### B. 50 °C → 15 °C Steam & ΔP Thermal Cycling
- **Setup:** 50 cycles of 50 °C / ≥95% RH steam + soap-surfactant mist (20 min) → 15 °C cool-down (15 min) with internal RH/temp/ΔP logger inside bench clamshell (SLS/cast-elastomer bumper stand-in); compare ePTFE oleophobic/hydrophobic vent vs. full ΔP-rated potting.
- **Pass (target):** Zero visible free condensation on display/EMR/PCB stack; internal peak ΔRH ≤ +10% above baseline and recovers to ≤ +3% after 24 h dry rest; no seal lift, vent occlusion, adhesive lift, or elastomer swelling; 0 false triggers on `HZ_1`–`HZ_4` per 10 min active spray.
- **Fail:** Moisture ingress/fogging, progressive cycle-over-cycle RH climb (vacuum pumping), thermal shutdowns during charge/draw, gasket delamination, or spray-induced haptic actuation.
- **Mitigation:** Add/upgrade oleophobic/hydrophobic ePTFE pressure-equalization vent or move to full ΔP-rated potting; re-verify skirt compression ratio.

### C. 48 h Wet-Dock Corrosion & Isolation Test
- **Setup:** Expose `D1`–`D5` (`DOCK_VBUS`, `DOCK_GND`, `DOCK_DATA_P`, `DOCK_DATA_N`, `DOCK_SENSE`) to 45 °C hard/mineral water + 1% surfactant for 48 h in two arms:
  - **Arm A (Unbiased / Floating Wet):** `HALL_DOCK_DET` inactive, `D1`–`D5` isolated/high-Z.
  - **Arm B (Fault Injection / Biased Gate Check):** Bridge pads with soap film while toggling dock proximity.
- **Pass (target):**
  - Arm A: leakage < 1 µA across any pad pair; Δcontact resistance ≤ +50 mΩ after rinse/dry; zero pitting, dendrites, meniscus film buildup, or discoloration under 20× inspection.
  - Arm B: `DOCK_VBUS` stays 0 V (load switch open) until **both** `HALL_DOCK_DET` asserts **and** `DOCK_SENSE` clears dry-impedance threshold; `DOCK_DATA_P`/`DOCK_DATA_N` enumerate cleanly once dry.
- **Fail:** Electrolytic pitting, salt dendrites, leakage current ≥ 1 µA, transient `DOCK_VBUS` energization across a wet bridge, or contact/enumeration failure.
- **Mitigation:** Raise dry-check threshold, widen pad pitch/drain channels, upgrade plating (thick Au/Rh), or cut over to Qi/Qi2 + wireless sync.

---

## 2. Pinout Clarification (`HZ_5–6`, `D3`/`D4`)
- `HZ_5–6` (`HAP_SDA`/`HAP_SCL`): 3.3 V **I²C bus** to haptic driver IC(s) (4 independent zones via I²C address/mux; direct PWM would require 4 pins or an external mux).
- `D3` (`DOCK_DATA_P`) / `D4` (`DOCK_DATA_N`): ESD-clamped **USB 2.0 `D+`/`D-` (primary; requires differential routing + gadget config) or UART TX/RX fallback** *(TBD pending BOM)*; renamed from `DP`/`DN` to avoid DisplayPort confusion; high-Z when undocked.

---

## 3. Kconfig / Wayland / udev Note (`SHOWER_LOCK` & `box_vault/` Safety)

### Kconfig Fragment (Yocto / Buildroot)
- **Enable:** `CONFIG_INPUT_EVDEV`, `CONFIG_KEYBOARD_GPIO` / `CONFIG_INPUT_GPIO_KEYS` (for `HZ_4`/`Z4_LOCK_IN` long-press and `HALL_DOCK_DET` wake), `CONFIG_I2C_CHARDEV` (for `HZ_5`/`HZ_6` `HAP_SDA`/`HAP_SCL` haptic drivers), `CONFIG_EXT4_FS` (or `F2FS_FS`/`BTRFS_FS`) with journaling + write barriers, `CONFIG_WATCHDOG` (thermal/brownout recovery).
- **Conditional:** `CONFIG_USB_GADGET` + `CONFIG_USB_CONFIGFS` / `CONFIG_USB_F_FS` only if retaining 5-pad USB 2.0 `DOCK_DATA_P`/`DOCK_DATA_N` wired sync.
- **Disable:** Unused bare capacitive touchscreen drivers (`CONFIG_INPUT_TOUCHSCREEN` subclasses) to kill shower-spray ghost events below userspace.

### Wayland Compositor (`SHOWER_LOCK`)
- Handle `SHOWER_LOCK` inside the **compositor**, never inside client apps.
- On `HZ_4` (`Z4_LOCK_IN`) long-press, enter modal compositor state that drops/consumes `HZ_1`–`HZ_3` (`UNDO`, `BRUSH`, `ERASER`) input events (and optionally EMR events per lock toggle) while triggering a distinct `HAP_SDA`/`HAP_SCL` confirmation pulse; emit a clean visual lock indicator so wet-hand taps cannot silently mutate canvases.

### udev & `box_vault/` Atomic Sync Safety
- **Rules:** Match `HALL_DOCK_DET` input/switch events and `DOCK_DATA_P`/`DOCK_DATA_N` gadget bind/unbind to notify a single privileged dock daemon (`TAG+="box_dock"`). Never flip `DOCK_VBUS` enable straight from udev—the daemon must verify `HALL_DOCK_DET` active **and** `DOCK_SENSE` dry-impedance pass first.
- **Commit protocol:** Write incoming sync/canvas payloads to a temp file on the same filesystem → `fsync(tmp_fd)` → atomic `rename()` into `box_vault/` → `fsync(dir_fd)` *(strictly after `rename()` to persist the directory entry)*. On `remove`/undock, `HALL_DOCK_DET` release, or thermal-trip udev event: immediately halt sync writes, abort uncommitted temp files, call `syncfs()`, and leave `box_vault/` quiescent so sudden power loss or steam shutdown never corrupts committed drawings.

---

## 4. Hard Trade-Off: Qi / Qi2 + Wireless Sync vs. 3-Pad / 5-Pad Dock

| Approach | Wins | Hard Cost |
| :--- | :--- | :--- |
| **Qi / Qi2 + Wireless Sync** | Zero exposed metal → eliminates wet-dock corrosion, soap-film shorts, and pad sealing cutouts. | Adds coil heat inside a sealed steam chassis, slower/higher-power wireless `box_vault/` sync, extra BOM/Z-height. **Qi2 (MPP) note:** adds an alignment ring magnet that directly overlaps the Halbach array and EMR ferrite sweep—must be tested together in Gate 1. |
| **3-Pad / 5-Pad Flush Dock** (`D1`–`D5`) | Cooler, higher-efficiency charging, zero Qi/Qi2 coil near the EMR plane, and deterministic wired sync (5-pad `DOCK_DATA_P`/`DOCK_DATA_N`). | Permanent corrosion/leakage/safety liability on exposed rear pads requiring airtight `HALL_DOCK_DET` + `DOCK_SENSE` gating and plating maintenance. |

**Gate 1 rule:** Keep **5-pad** (`D1`–`D5`) as baseline only if Arms A/B pass; fall back to **3-pad** (`VBUS`/`GND`/`SENSE` + Wi-Fi/BLE sync) first to delete `DOCK_DATA_P`/`DOCK_DATA_N` ESD/leakage exposure; pay the EMR/thermal/Z-height penalty of **Qi / Qi2 (MPP) + wireless** only if exposed power pads fail corrosion or dry-check safety.
