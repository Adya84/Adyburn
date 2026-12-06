# Install Adyburn

[Back to Adyburn](../README.md) · [Downloads](downloads.md)

## 1. Download and extract

Download the [current Windows test pack](https://github.com/Adya84/Adyburn/releases/download/test-channel/Adyburn-Test-Pack.zip), or a fixed version from [Downloads](downloads.md). These releases are for Windows PCs; other operating-system builds are not provided here.

Right-click the ZIP and choose **Extract All**. Open the extracted folder rather than running the installer from inside the ZIP.

| File or folder | Purpose |
| --- | --- |
| Adyburn-Setup.exe | Application installer |
| README.txt / START-HERE.txt | Instructions you can read offline |
| Sample designs | Small SVG designs for positioning tests |
| TEST-CHECKLIST.txt | Checklist for testing on your PC |
| Drivers | Separate optional USB-driver installer and notes |

## 2. Install and launch

1. Close Adyburn and other Adyburn install/uninstall windows.
2. Double-click **Adyburn-Setup.exe**.
3. Review the installation folder and shortcut option, then choose **Install**.
4. Launch Adyburn from the desktop shortcut or Start menu.
5. Check the installed version in the top bar.

The installer normally uses a per-user installation. USB drivers are a separate step; installing the app does not install every controller's driver.

For access-denied, locked-file or security-detection problems, see [Troubleshooting](troubleshooting.md).

## 3. Set up your machine

Open **Laser setup** and follow [Laser setup](laser-setup.md). Check bed dimensions, output origin and full-power scale before connecting. Check the [compatibility table](compatibility.md) for supported configurations.

Saved setup settings are reused for new projects. An existing project can contain its own laser settings, so check those when opening it.

## 4. Make a first project

Follow [Your first project](first-project.md). Begin with a small design and **Zero-power test** enabled. On-screen Preview alone does not establish that physical positioning is correct.

## Install an update

1. Save your project and finish the laser operation.
2. Click **Updates**, or **Help > Check for updates**.
3. Read the notes and choose **Download and install** if a newer build is available.
4. Follow the installer, reopen Adyburn and check the top-bar version.
5. Review your saved laser and material settings before the next job.

The updater checks the publisher signature and installer checksum. A notification alone does not install an update. A much older build without online updates needs a current installer once.

[Next: Laser setup](laser-setup.md)
