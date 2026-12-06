# Help test the Adyburn beta

[Back to Adyburn](../README.md) · [Report a bug](https://github.com/Adya84/Adyburn/issues/new?template=bug_report.yml) · [Request a feature](https://github.com/Adya84/Adyburn/issues/new?template=feature_request.yml)

Adyburn is a beta/test application under active development. Community testing helps identify faults, improve the workflow and establish which exact machines and firmware work. A feature request is welcome, but does not guarantee a delivery date or compatibility.

You can help without a connected laser: test installation, importing, resizing, saving projects and the guides. Only attempt physical tests on a supported configuration you can operate safely.

## Report a problem

1. Stop safely and record the exact message.
2. Note the Adyburn version shown in the top bar.
3. Use **Save test report** in **Laser / USB**, where available. If safely stopped, save it before disconnecting so the relevant information is retained.
4. Click **Report a bug**, or [open the GitHub bug form](https://github.com/Adya84/Adyburn/issues/new?template=bug_report.yml).
5. Add Windows version, exact laser model, controller/firmware, USB/TCP, steps taken, expected behavior and actual behavior.
6. Attach a screenshot or a small example project/G-code file if useful. Review attachments for personal information before submitting through your GitHub account.

Issues are public. The app opens the form; it does not silently upload your files. Track replies and follow-up tests on the issue page. Do not repeatedly fire the laser to reproduce an unexplained fault; use safe movement-only evidence where possible.

## Suggest a feature or another laser

[Open a feature request](https://github.com/Adya84/Adyburn/issues/new?template=feature_request.yml). Explain the problem you want to solve, how you would expect it to work, and why it would help. For laser compatibility, include the exact make, model, controller, firmware, connection and any manufacturer documentation you have. Mention whether you can help test a future build.

Search [existing issues](https://github.com/Adya84/Adyburn/issues) first. Add useful details to an existing report rather than creating duplicates. Improvements to these walkthroughs can also be requested there.

## First test on another PC

Use a fixed [versioned pack](downloads.md) when comparing results with a friend. Record the exact machine/controller rather than only its make.

### Installation and editing

- [ ] Installation finishes and the top bar shows the expected version.
- [ ] Saved profile, bed size and origin survive a restart.
- [ ] Import, text, resize, position, Undo and project save/open work.
- [ ] Drawing/job controls and the separate top-right Donate button are accessible.

### Connection and movement only

- [ ] The expected controller is identified and reports a usable state.
- [ ] A small in-bounds design runs with **Zero-power test on**, correctly positioned and without engraving.
- [ ] Cancelling the five-second countdown causes no job motion.
- [ ] STOP interrupts streaming; reconnecting and rechecking the origin work.
- [ ] Pause/Resume work where supported; they are unavailable for the Smoothieware adapter.

### Small engraving and saved settings

Only proceed after positioning works, with known settings and manufacturer-required protection.

- [ ] A small outline engraves at the intended layer settings.
- [ ] Successful completion returns to the first engraving point with power off.
- [ ] STOP/fault does not cause automatic return.
- [ ] Material presets save, survive a restart and apply to the intended layer.
- [ ] Applying a preset starts no job and leaves Zero-power test unchanged.
- [ ] Updates and the bug-report/donation/companion links behave as expected.

Include both passed and failed checks in your report. One successful test does not establish support for every model or firmware.
