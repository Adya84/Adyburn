# Troubleshooting

[Back to Adyburn](../README.md) Ã‚· [Report a bug](https://github.com/Adya84/Adyburn/issues/new?template=bug_report.yml)

## No USB port appears

Check power and a USB data cable, close other programs using the connection, then open **Connect laser / USB** and choose **Refresh ports**. Check Windows device detection and the manufacturer's driver requirements. CH341 is not a universal driver.

Without a laser attached there is no controller to identify or operate. Editing and on-screen Preview remain available.

## It moves but does not engrave

1. Check whether **Zero-power test** is still on.
2. Check that the artwork's layer is enabled and its **Power %** is nonzero.
3. Use **Apply power** for an edited toolbar value, then review the layer.
4. Check the intended source where applicable, especially LP5 diode/fibre.
5. Save a test report for any power-scale or laser-mode mismatch; resolve it using the machine's supported setup procedure.
6. Check the machine's interlocks, key switch and source against its operating instructions.

For Smoothieware, also check the restricted [adapter setup](laser-setup.md): verified maximum S=1, live override 100% and automatic power enabled.

## Hold or an unexpected pause

Adyburn pauses streaming when a supported controller reports Hold or a safety-door pause. Check the machine controls and fault message. Resume becomes available only when the supported adapter/controller is ready.

Resolve an unexplained fault before resuming. Save the exact error and a test report. Smoothieware's experimental adapter has no Pause/Resume.

## Alarm or STOP

STOP normally invalidates the connection; reconnect and recheck the origin before a new job. Cancelling the five-second countdown sends no job commands and normally needs no reconnection.

Resolve an Alarm's cause before clearing it. On Smoothieware, initial Alarm defers the laser probe until **Clear alarm** succeeds. Do that before Home. Clearing an already-clear Smoothieware alarm is refused.

## Position, size or zero is wrong

Check bed dimensions, output origin and the current project's embedded settings. Confirm homing and work origin; use **Set XY zero** where appropriate. Use a small movement-only test before any powered run.

**Center on bed** changes artwork placement. [Centre-dot preview](centre-preview.md) is a separate, restricted diode-GRBL feature in 0.5.3. Successful-job return goes to the **first engraving point**, not machine home.

## No automatic return

Return is unavailable after STOP, a fault or a lost connection. Manual return also becomes invalid after reconnecting, changing XY zero, homing or changing the profile. Successful completion and the same valid connection/coordinates are required.

## Installer or update problems

For access denied or a locked file, close Adyburn and other install/uninstall windows, then retry the current installer. It includes replacement handling for an older read-only uninstaller issue. If the error persists, report the exact path and screenshot; keep saved projects/settings intact.

If a security tool blocks a file, report the detection and download source. Do not disable security software for an unexplained detection.

For a failed update check, check connectivity and retry. Report signature/checksum errors rather than substituting an unverified file. Review [release notes](https://github.com/Adya84/Adyburn/releases) and [download choices](downloads.md).

## What to send

Use **Save test report** in **Laser / USB**, where available. Include app/Windows versions, exact laser/controller, firmware, USB/TCP, steps and full error. Review attachments for personal information before posting publicly.

[Bug-report walkthrough](testing-and-bug-reports.md)
