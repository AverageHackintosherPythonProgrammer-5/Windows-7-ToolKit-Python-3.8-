<div align="center">

# Aero Win7 Toolkit Modifier

### A Windows 7 customization toolkit, with a little Aero nostalgia

A Python desktop utility for exploring Windows 7 tweaks, managing an offline Windows 7 installation from a newer Windows PC, and browsing legacy software downloads. Linux users can run the interface in safe preview mode.

[![Windows](https://img.shields.io/badge/Windows-7%20%7C%2010%20%7C%2011-0078D6?style=for-the-badge&logo=windows&logoColor=white)](#supported-operating-systems) [![Linux](https://img.shields.io/badge/Linux-preview%20mode-FCC624?style=for-the-badge&logo=linux&logoColor=black)](#linux-support) [![Python](https://img.shields.io/badge/Python-3.8%2B-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)

**[Getting started](#getting-started) · [Linux support](#linux-support) · [Windows support](#windows-support) · [Known limitations](#known-limitations)**

</div>

---

## What is it?

Aero Win7 Toolkit has three launch modes:

- **Windows host mode:** run on Windows 10/11 to make selected changes to a separate, offline Windows 7 installation.
- **Windows 7 self-mode:** run directly on Windows 7 (NT 6.1) to adjust the current user's supported settings.
- **Linux preview mode:** run the desktop interface, browse the tweak catalog, and view software links. It does **not** edit Windows registries or run Windows installers from Linux.

The interface takes inspiration from the Windows 7 Aero era. Under the hood, it is a Python/Tkinter application with a registry-tweak catalog, backups, logging, and a software download queue. Some entries are experimental, so review changes before applying them.

## Features

- **10 tabs:** Explorer, Taskbar & Start, Desktop & Aero, Performance, Privacy, Security, Network, Accessibility, Maintenance, and Software.
- **256 tweak entries** with descriptions, risk labels, and Enable / Disable / Keep current choices.
- **Separate operating modes** with OS checks and an offline-target safety gate.
- **Linux preview launcher** that checks for Python 3 and Tkinter and attempts to install missing packages through the detected system package manager.
- **Windows Python checks:** Windows 7 mode expects Python 3.8.10; the Windows 10/11 host launcher accepts Python 3.8+ with Tkinter.
- **Backups and logs** for supported Windows changes.
- **Aero-inspired wallpaper and banner** included with the project.
- **Official-source software catalog** and a guarded quiet-install workflow on supported Windows modes.

## Getting started

### Windows host mode — edit an offline Windows 7 installation

**Supported host OS:** Windows 10 or Windows 11. The Windows 7 target must be offline; host mode is designed to reject the currently running Windows installation.

1. Download and extract the project ZIP, or clone the repository.
2. Right-click `launch_host.bat` and choose **Run as administrator**.
3. If Python 3.8+ with Tkinter is missing, the launcher opens the official Python download page. Install Python with Tcl/Tk support, then run the launcher again.
4. Select the offline Windows 7 volume, validate it, choose a profile, and review the changes before applying them.

```powershell
git clone <repository-url>
cd AeroWin7Toolkit
launch_host.bat
```

Replace `<repository-url>` with your repository URL. Alternatively, use **Code → Download ZIP** on GitHub.

### Windows 7 self-mode

**Supported OS:** Windows 7 SP1, 32-bit or 64-bit, reporting NT 6.1. The launcher is intentionally restricted to Windows 7.

1. Copy/extract the project on the Windows 7 PC.
2. Run `launch_windows7.bat`.
3. If Python 3.8.10 is missing, the launcher attempts the documented legacy setup path; setup does not add Python to `PATH`.
4. Review tweaks and back up important data before applying changes.

Python 3.8 is end-of-life. Use it only where needed for this legacy project, preferably on an offline or isolated Windows 7 machine.

## Linux support

Linux support is currently **preview-only**. The app opens and lets you browse the interface/catalog, but Windows registry changes, Windows profile-hive edits, Windows control-panel actions, wallpaper installation, and Windows `.exe` installer execution are Windows-only features.

### Linux distributions with a supported package-manager path

These are intended package-install paths, not a claim that every distro/release has been tested on physical hardware. Python 3 and Tkinter must be available for the same Python interpreter.

| Distribution family | Example supported releases | Package manager | Tkinter package used by launcher |
| --- | --- | --- | --- |
| Ubuntu | 20.04 LTS and newer | APT | `python3-tk` |
| Debian | 11 and newer | APT | `python3-tk` |
| Linux Mint | 20 and newer | APT | `python3-tk` |
| Fedora | 38 and newer | DNF | `python3-tkinter` |
| RHEL-compatible systems | Current releases with DNF/YUM repositories | DNF/YUM | `python3-tkinter` |
| Arch Linux | Rolling release | Pacman | `tk` |
| Manjaro | Current stable release | Pacman | `tk` |
| openSUSE Leap / Tumbleweed | Current supported releases | Zypper | `python3-tk` (package name can vary by release) |

Other distributions may work if they provide **Python 3.8+**, **Tkinter/Tcl-Tk**, and a graphical desktop session. The launcher recognizes APT, DNF, YUM, Pacman, and Zypper. Package names vary; if automatic setup fails, install Python 3 and its Tk/Tcl binding using your distribution's official repositories.

### Run on Linux

1. Extract the project ZIP.
2. Open a terminal in the extracted `AeroWin7Toolkit` folder.
3. Run:

```bash
./launch_linux.sh
```

The script checks for `python3` and Tkinter. If Tkinter is missing, it uses the detected package manager and `sudo` to install the relevant package. It may ask for your password. Review the script before running it; package installation requires your approval through the normal system privilege prompt.

To start manually after installing dependencies:

```bash
python3 -m aero_toolkit --mode linux
```

No third-party Python packages are required; the app uses the Python standard library and Tkinter. A graphical desktop session is required. WSL without a configured GUI is not a supported graphical environment.

## Supported operating systems at a glance

| OS | Can launch? | Available mode | Important notes |
| --- | --- | --- | --- |
| Windows 7 SP1 (NT 6.1) | Yes | Self mode | Python 3.8.10 + Tkinter; legacy OS, use cautiously |
| Windows 8 / 8.1 | No supported mode | — | Launcher intentionally rejects these versions |
| Windows 10 | Yes | Host mode | Python 3.8+ + Tkinter; administrator rights may be needed |
| Windows 11 | Yes | Host mode | Python 3.8+ + Tkinter; targets an offline Windows 7 install |
| Ubuntu / Debian / Mint | Yes | Linux preview | Python 3 + Tkinter; no Windows changes |
| Fedora / DNF-based systems | Yes | Linux preview | Python 3 + Tkinter; no Windows changes |
| Arch / Manjaro | Yes | Linux preview | Python 3 + Tkinter; no Windows changes |
| openSUSE | Yes, if packages are available | Linux preview | Python 3 + Tkinter; package name may vary |
| macOS | Not currently supported | — | No macOS launcher or mode is provided |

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

The catalog contains 256 entries, including experimental registry values. This is the number of available actions, not a guarantee that every action has been verified on every edition or physical machine.

## Software downloads

The catalog includes selected older releases of 7-Zip, SumatraPDF, VLC, and Firefox ESR for Windows 7, plus a link to the official Notepad++ releases page. Check publisher details and compatibility before installing anything.

Downloading a file is separate from installing it. Linux preview mode will not execute Windows installers. On Windows, inspect each downloaded package and its signature before using the quiet-install workflow.

## Backups and logs

On Windows, user data is stored under `%APPDATA%\AeroWin7Toolkit\`. On Linux, it is stored under `~/.config/AeroWin7Toolkit/` unless `APPDATA` is set.

- **Backups:** snapshots of values before supported Windows changes.
- **Logs:** `toolkit.log` in the toolkit's application-data folder.
- **Downloads:** managed in the toolkit's application-data folder.

Keep a separate backup of important data or a VM snapshot before testing experimental changes. A registry backup is not a substitute for a full system backup.

## Known limitations

- Linux mode is a preview/catalog mode, not a Linux-native Windows-tweaking implementation.
- Linux distribution entries above describe supported dependency-install paths; they are not a claim of full testing on every listed release.
- The project has not been validated on a physical Windows 7 system in every configuration.
- Experimental registry tweaks may be ignored, have no visible effect, or cause unwanted behavior.
- Some Windows settings require Explorer to restart, sign-out, or reboot.
- Host mode edits the selected offline profile; it does not automatically change every user account.
- Windows 7 has been out of Microsoft support since January 2020. This toolkit cannot restore security updates or make unsupported software safe for internet use.

## Contributing

Bug reports, tested tweaks, documentation fixes, and sensible feature ideas are welcome. For new registry actions, include the key, value name, expected data, Windows versions tested, and a way to undo the change. For Linux issues, include the distribution/version and output from `python3 --version` and `python3 -c 'import tkinter; print(tkinter.TkVersion)'`.

## Disclaimer

This is an independent community project and is not affiliated with or endorsed by Microsoft. Windows and Windows 7 are trademarks of Microsoft. Registry editing and software installation can cause problems; review changes and back up your system before applying them.

## License

Check the repository's `LICENSE` file for the terms that apply to this project. Third-party applications remain subject to their respective publishers' licenses.

---

<div align="center">

Thanks for stopping by. 💙

**Made for Windows 7 fans, legacy-PC tinkerers, and Linux users who want to explore the toolkit.**

</div>
