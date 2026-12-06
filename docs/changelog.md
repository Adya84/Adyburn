# Recent test builds

[Back to Adyburn](../README.md) · [All releases](https://github.com/Adya84/Adyburn/releases)

## 0.5.3 — centre-dot preview and refresh crash fix

[Release notes](https://github.com/Adya84/Adyburn/releases/tag/v0.5.3-test.1) · [Centre-preview walkthrough](centre-preview.md)

- Adds Centre preview and Stop preview for confirmed diode lasers on supported GRBL-family profiles.
- Uses selected/whole design bounds, laser-off travel, fresh Idle and independent low aiming power.
- Blocks jobs during preview; preserves layer/material/profile settings and prior job elapsed time.
- Clears diode confirmation on reconnection; faults and travel cancellation halt/reset without replay.
- Fixes timer refresh crashes with transient missing or unsupported controller profiles, without weakening connection validation.
- LP5/Smoothieware pointer preview remains unavailable. Host/cable loss can leave the beam on; physical stop controls remain essential.

## 0.5.2 — prominent donation button

[Release notes and downloads](https://github.com/Adya84/Adyburn/releases/tag/v0.5.2-test.1)

- Moves Donate out of the utility toolbar into a larger separate gold button at the top right.
- Keeps the existing PayPal destination, laser setup and editing controls.
- Adds a shareable GitHub beta welcome page, download links, walkthroughs, testing guidance and feature requests.

Controller behavior and compatibility limits remain those of 0.5.1.

## 0.5.1 — experimental Smoothieware adapter

[Release notes and downloads](https://github.com/Adya84/Adyburn/releases/tag/v0.5.1-test.1)

- Adds a separate experimental Smoothieware v1 CNC/GRBL-mode USB adapter, maximum S=1 only.
- Adds fractional power, read-only identity/laser probes, explicit scale verification and runtime override guards.
- Uses unpowered rapid moves for movement-only tests and return; clears manual firing before motion.
- Handles startup Alarm with a deferred laser probe; Home requires Idle.
- Leaves Smoothieware Pause/Resume unavailable.
- Expands compatible opt-in TCP to existing GRBL-family profiles and adds the compatibility/requirements window.

Physical validation and the remaining Marlin, DSP, galvo and vendor backends are unfinished.

## 0.5.0 — GRBL expansion and support links

[Release notes and downloads](https://github.com/Adya84/Adyburn/releases/tag/v0.5.0-test.1)

- Adds experimental GRBL-M3, GRBL-LPC, GRBL-STM, grblHAL and FluidNC profiles.
- Adds TCP for grblHAL/FluidNC, plus Report a bug and Donate.
- Preserves existing TTS-10/LP5 settings, materials, controls, timers and signed updates.

The M3 profile is restricted to GRBL 1.1 laser mode; older firmware remains unsupported.

## 0.4.9 — full controls restored

[Release notes and downloads](https://github.com/Adya84/Adyburn/releases/tag/v0.4.9-test.1)

- Restores the full working control layout with the dark theme and original gold logo.
- Restores visible W/H, X/Y, aspect lock and Apply position / size.
- Wraps toolbars instead of hiding controls in overflow.
- Retains materials, countdown/timers, safeguards, updates and Slate Studio access.
