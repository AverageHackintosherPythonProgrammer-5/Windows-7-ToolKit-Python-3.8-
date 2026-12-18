# Windows-7-ToolKit-Python-3.8-
<div align="center">

# Aero Win7 Toolkit Modifier

### A Windows 7 customization toolkit, with a little Aero nostalgia

A Python desktop utility for tweaking Windows 7, managing an offline Windows 7 installation from a newer PC, and preparing a small collection of legacy-compatible software installers.

[![Platform](https://img.shields.io/badge/Platform-Windows%207-0078D6?style=for-the-badge&logo=windows&logoColor=white)](#compatibility) [![Python](https://img.shields.io/badge/Python-3.8-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/) [![License](https://img.shields.io/badge/License-See%20LICENSE-lightgrey?style=for-the-badge)](#license)

**[Getting started](#getting-started) · [Features](#features) · [Known limitations](#known-limitations) · [Issues](../../issues)**

</div>

---

## What is it?

Aero Win7 Toolkit is a Windows 7-focused customization project with two ways to use it:

- **Host mode:** run it on Windows 10/11 and make selected changes to a separate, offline Windows 7 installation.
- **Windows 7 mode:** run it on the Windows 7 machine itself and change settings for the current user.

The interface takes inspiration from the Windows 7 Aero era. Under the hood, it is a Python/Tkinter application with a registry-tweak catalog, backups, logging, and a small software download queue. It's a tinkering project, so expect some experimental entries—not every tweak is suitable for every PC.

## Features

- **10 tabs** covering Explorer, Taskbar & Start, Desktop & Aero, Performance, Privacy, Security, Network, Accessibility, Maintenance, and Software.
- **256 tweak entries** with descriptions, risk labels, and Enable / Disable / Keep current choices.
- **Two operating modes**, with separate checks for the running OS and offline Windows 7 targets.
- **Python setup checks:** Windows 7 mode looks for Python 3.8 and can download the official Python 3.8.10 installer if needed. The installer is checked before setup and Python is installed without adding it to `PATH`. On newer Windows versions, the launcher directs you to Python's official download page instead.
- **Backups and logs** to help track changes and recover supported registry values.
- **Aero-inspired wallpaper and banner** included with the project.
- **Software downloads** for selected legacy-compatible applications, with a separate quiet-install workflow.

## Getting started

### Option A — modify an offline Windows 7 installation

Use this option when the Windows 7 installation is on another drive or mounted image. The target must be offline; host mode is designed to reject the currently running Windows installation.

1. Download or clone this repository on a Windows 10/11 PC.
2. Extract the files if you downloaded a ZIP.
3. Right-click `launch_host.bat` and select **Run as administrator**.
4. Select the Windows 7 volume, validate it, and choose the profile you want to edit.
5. Review the selected tweaks and apply only the changes you want.

```powershell
git clone <repository-url>
cd AeroWin7Toolkit
launch_host.bat
```

Replace `<repository-url>` with the URL of your fork or clone. You can also use **Code → Download ZIP** on GitHub.

### Option B — run directly on Windows 7

1. Copy the project folder to the Windows 7 PC.
2. Run `launch_windows7.bat`.
3. The launcher and application check that the OS is **NT 6.1** before entering self-mode.
4. Review the tweaks before applying anything.

Windows 7 requires Python 3.8.10, the final Python 3.8 release. Python 3.8 is no longer supported, so keep this setup for legacy or offline use where possible.

## The 10 tabs

| Tab | What you'll find |
| --- | --- |
| Explorer | File extensions, folders, and Explorer preferences |
| Taskbar & Start | Taskbar and Start menu options |
| Desktop & Aero | Desktop appearance and window preferences |
| Performance | Selected visual and responsiveness settings |
| Privacy | Per-user privacy-related preferences |
| Security | Selected Windows policy and security-related values |
| Network | Internet and network-related preferences |
| Accessibility | Accessibility-related options |
| Maintenance | Backups and supported cleanup tools |
| Software | Download catalog and installer queue |

The catalog contains 256 entries, including experimental registry values. The number is a count of available actions, **not** a claim that every action has been verified on real hardware or every Windows 7 edition.

## Software downloads

The included catalog covers selected older releases of 7-Zip, SumatraPDF, VLC, and Firefox ESR for Windows 7, plus a link to the official Notepad++ releases page. Compatibility and support status can change, so check the publisher's current information before installing anything.

Downloads are a separate action from installation. Review the package and its publisher information first. Host mode prepares an install queue for the Windows 7 machine; it does not run those installers on the Windows 10/11 host. Quiet installation is convenient, but it also means you may not see an installer's prompts—use it only for software you trust.

## Backups and logs

The toolkit stores its user data under `%APPDATA%\AeroWin7Toolkit\`.

- **Self-mode backups:** snapshots of registry values before supported changes.
- **Host-mode backups:** copies of the selected offline profile hive before editing.
- **Logs:** `toolkit.log` in the toolkit's application-data folder.

Keep a separate backup of important data or a VM snapshot before testing experimental changes. A registry backup is useful, but it is not a substitute for a full system backup.

## Compatibility

| Mode | Intended environment | Runtime |
| --- | --- | --- |
| Host | Windows 10/11, targeting an offline Windows 7 installation | Python 3.8+ with Tkinter |
| Self | Windows 7 only (NT 6.1) | Python 3.8.10 with Tkinter |

The launcher checks the OS version before starting. Host mode is not intended to modify the live Windows installation, and self-mode is deliberately restricted to Windows 7.

## Known limitations

- The project has not been validated on a physical Windows 7 system in every supported configuration.
- Experimental registry tweaks may be ignored, have no visible effect, or cause unwanted behavior. Apply them one at a time.
- Some settings need Explorer to restart, a sign-out, or a reboot before they take effect.
- Host mode edits the selected profile; it does not automatically change every user account.
- Windows 7 has been out of Microsoft support since January 2020. This toolkit cannot restore operating-system security updates or make unsupported software safe for internet use.

If something breaks, include the Windows version, mode, the tweak name, and relevant log output when opening an issue. Please don't post personal data or full registry exports.

## Contributing

Bug reports, tested tweaks, documentation fixes, and sensible feature ideas are welcome. Open an issue first for larger changes so we can discuss the approach. If you submit new registry actions, include the key, value name, expected data, Windows versions tested, and a way to undo the change.

## Disclaimer

This is an independent community project and is not affiliated with or endorsed by Microsoft. Windows and Windows 7 are trademarks of Microsoft. Registry editing and software installation can cause problems; you are responsible for reviewing changes and backing up your system before applying them.

## License

Check the repository's `LICENSE` file for the terms that apply to this project. Third-party applications remain subject to their respective publishers' licenses.

---

<div align="center">

Thanks for stopping by. 💙

**Made for Windows 7 fans, legacy-PC tinkerers, and anyone who still misses Aero.**

</div>
