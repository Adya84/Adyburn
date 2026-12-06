# Laser compatibility

[Back to Adyburn](../README.md) Ã‚· [Setup walkthrough](laser-setup.md)

This page describes **0.5.3**. Compatibility depends on the exact controller, firmware, connection and configuration, not just a brand name.

An implemented adapter exists in the software. Simulator/regression checks do not establish that every physical model or firmware works. Record the exact model and firmware when testing.

| Profile | Connection | Current limits |
| --- | --- | --- |
| TTS-10 / generic GRBL | USB; compatible opt-in TCP | Existing GRBL path; powered jobs require matching reported full-power scale and laser mode |
| LaserPecker 5 | USB | LP5-specific interface, firmware 8.0.0+, scale 255; other models, rotary and slide not covered |
| GRBL-M3 | USB; compatible opt-in TCP | Experimental GRBL **1.1 laser-mode** profile; older legacy M3 firmware unsupported |
| GRBL-LPC / GRBL-STM | USB; compatible opt-in TCP | Experimental; model/firmware hardware validation needed. GRBL-STM does not prove Gerbil model compatibility |
| grblHAL / FluidNC | USB; compatible TCP | Experimental, with family identification; verify hardware and endpoint configuration |
| Smoothieware | USB | Experimental **v1 CNC/GRBL mode, maximum S=1** only; explicit scale verification required; no Pause/Resume |

The app's **Laser > Laser compatibility and requirements** window distinguishes available adapters from remaining work.

## Unfinished live backends

- Marlin and SnapMaker-specific Marlin handling.
- Ruida, Trocen-AWC, TopWisdom and ZhiYuan DSP/vendor protocols.
- EZCAD2/JCZ, EZCAD3 and BSL/SeaCAD galvo protocols.
- Vendor/model-specific xTool, ACCELaser, CanCam, Cubiio, Emblaser, Epilog, Fabkit and iLaser handling.
- LinuxCNC and remaining non-GRBL custom G-code / HTTP flavors.

A particular model may offer a genuinely compatible generic GRBL interface, but that must be established for its exact controller. A generic profile does not add missing vendor commands, calibration, attachments or safety behavior.

## Other pending features

- Centre-dot preview on LP5/Smoothieware and other non-GRBL adapters.
- Universal make/model coverage.
- LP5 rotary and slide extensions.
- Real-controller validation for new experimental adapters.

Do not use an unsupported controller through an unrelated profile. If uncertain, [report your model/controller details](https://github.com/Adya84/Adyburn/issues/new?template=bug_report.yml) or [request support](https://github.com/Adya84/Adyburn/issues/new?template=feature_request.yml).

[Centre-dot preview](centre-preview.md) is available for explicitly confirmed diode lasers on the supported GRBL-family profiles. It is not a CO2/fibre aiming mode.
