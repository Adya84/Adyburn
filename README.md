# Adyburn

Windows software for preparing artwork, running laser jobs and saving your tested material settings.

> **Beta testers welcome.** Adyburn is still being developed. Please help by testing the workflow, reporting bugs and suggesting useful features. Start with the walkthroughs below and check your machine's compatibility before a physical test.

**[Download the current Windows test pack](https://github.com/Adya84/Adyburn/releases/download/test-channel/Adyburn-Test-Pack.zip)** Ã‚· **[Installation walkthrough](docs/getting-started.md)** Ã‚· **[Report a bug](https://github.com/Adya84/Adyburn/issues/new?template=bug_report.yml)**

**[Help test the beta](docs/testing-and-bug-reports.md)** Ã‚· **[Request a feature or laser support](https://github.com/Adya84/Adyburn/issues/new?template=feature_request.yml)** Ã‚· **[Donate via PayPal](https://paypal.me/graffidoodle)**

This repository hosts Adyburn's test downloads, user guides and issue tracker. Check the [compatibility guide](docs/compatibility.md) before connecting: support for every make/model or every LightBurn controller family is not complete.

![Adyburn 0.5.3 editor with drawing tools, laser controls and the design-size inspector](docs/images/adyburn-editor.png)

*Example project in Adyburn 0.5.3; no laser is connected in this screenshot.*

## Download and install

1. [Download the Windows test pack](https://github.com/Adya84/Adyburn/releases/download/test-channel/Adyburn-Test-Pack.zip).
2. Right-click the ZIP and choose **Extract All**.
3. Open the extracted folder and run **Adyburn-Setup.exe**.
4. Follow the installer, then open Adyburn from your desktop or Start menu.
5. Follow [Laser setup](docs/laser-setup.md), then [Your first project](docs/first-project.md).

The pack includes instructions, sample designs, a test checklist and separate optional drivers. Use the release ZIP or installer, not GitHub's **Source code** downloads or **Code > Download ZIP**.

[Download choices and fixed version links](docs/downloads.md) Ã‚· [All test releases and notes](https://github.com/Adya84/Adyburn/releases)

## Walkthroughs

| Guide | What it covers |
| --- | --- |
| [Install Adyburn](docs/getting-started.md) | First installation, pack contents and installing a newer build |
| [Laser setup](docs/laser-setup.md) | TTS-10, LP5, custom beds, USB, TCP and experimental Smoothieware |
| [Your first project](docs/first-project.md) | Import, resize, layers, preview, positioning and engraving |
| [Materials and updates](docs/materials-and-updates.md) | Save Slate/Wood settings, reuse presets and manage updates |
| [Centre-dot preview](docs/centre-preview.md) | Move to the design centre and control the low-power diode aiming beam |
| [Compatibility](docs/compatibility.md) | Available adapters, restrictions and unfinished support |
| [Troubleshooting](docs/troubleshooting.md) | Connection, firing, Hold/Alarm, positioning and installation problems |
| [Testing and bug reports](docs/testing-and-bug-reports.md) | A test checklist and how to submit useful evidence |
| [Recent changes](docs/changelog.md) | Changes in recent test builds |

These guides describe **0.5.3**. The current-test download can advance to a newer build; check its release notes and the version in the app's top bar.

## Features

- Drop images or SVG artwork onto the canvas; add text and simple shapes.
- Move, resize, rotate and mirror; weld, intersect, subtract and offset outlines.
- Set layer speed, power, passes and outline/fill options.
- Save projects, bed settings and tested material presets.
- View an on-screen path preview and estimate motion time.
- Run movement-only tests with a five-second start countdown.
- See elapsed job time and return to the first engraving point after successful completion.
- Check for signed test updates inside Adyburn.

**Preview** shows planned paths on screen. **[Centre preview](docs/centre-preview.md)** moves to selected artwork (or the whole design) and enables a separate low-power dot on supported diode GRBL setups. Use **Stop preview** to switch it off.

## Laser support

The TTS-10/GRBL and LP5-specific paths are present. Additional GRBL-family adapters and the restricted Smoothieware v1 CNC adapter are experimental. Simulator checks do not prove that every physical model or firmware works. Marlin, DSP, galvo and remaining vendor backends are unfinished.

Read the [compatibility table](docs/compatibility.md) for exact limits. Before a powered job, follow the manufacturer's enclosure, extraction and protective-equipment guidance, verify the origin and run a movement-only test. Supervise operation; software STOP does not replace the physical emergency stop.

## Help and support

[Open a bug report](https://github.com/Adya84/Adyburn/issues/new?template=bug_report.yml) with the app version, Windows version, exact laser/controller, error and steps to reproduce. **Report a bug** in the app opens the same form. Review attachments for personal information: GitHub issues are public.

[Support Adyburn through PayPal](https://paypal.me/graffidoodle), or use the large **Donate** button at the top right of the app. Donations are optional.

[Slate Studio releases](https://github.com/Adya84/slate-studio/releases) are available separately for preparing photos. **Get Slate Studio** opens its download; export your processed image there and import it into Adyburn.
