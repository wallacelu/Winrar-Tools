# WinRAR Tools — Automated Deployment & Configuration

![PowerShell](https://shields.io)
![Platform](https://shields.io)
![License](https://shields.io)
![Version](https://shields.io)

A modular PowerShell automation suite for silently deploying, configuring, customizing context menus, and removing **WinRAR** on Windows. Built for system administrators, power users, and automated deployment pipelines (Microsoft Intune, SCCM, MDT).

## ✨ Features
* **Zero-Touch Silent Deployment:** Unattended installation driven by centralized flags in `config.txt`.
* **Shell & Context Menu Tweaks:** Configure cascaded context menus, file associations (`.rar`, `.zip`, `.7z`, `.tar`), and desktop/start menu shortcuts automatically.
* **License / Key Auto-Deployment:** Automatically places your valid `rarreg.key` into the installation directory if provided.
* **Intune / SCCM Ready:** Includes a dedicated detection script (`test-winrar.ps1`) with standard exit codes (`0` / `1`).
* **Modular Architecture:** Shared helper functions (logging, config parsing, admin checks) are isolated in `common.ps1`.

## 📋 Prerequisites
* **OS:** Windows 10 / Windows 11 (x64)
* **PowerShell:** Version 5.1 or later
* **Privileges:** Administrator rights required

## 📁 Repository Structure
```text
├── install-winrar.ps1     # Main script for silent installation and initial setup
├── configure-winrar.ps1   # Applies file associations, shell integration, and UI preferences
├── uninstall-winrar.ps1   # Performs a clean, silent uninstallation and registry cleanup
├── test-winrar.ps1        # Detection script for Intune/SCCM (returns Exit 0 or 1)
├── common.ps1             # Shared helper functions and configuration loader
├── config.txt             # User-editable deployment parameters and feature flags
├── README.md              # Project documentation
└── LICENSE                # MIT License
```

## 🚀 Quick Start

1. **Clone the repository** (or download from [Releases](https://github.com)):
   ```powershell
   git clone https://github.com
   cd winrar-tools
   ```

2. **Customize `config.txt`** by setting flags (`1` = Enable, `0` = Disable) to match your preferences.

3. **Open PowerShell as Administrator** and execute the desired script:
   ```powershell
   # Install and configure WinRAR
   .\install-winrar.ps1

   # Apply shell & context menu preferences only
   .\configure-winrar.ps1

   # Verify installation status (Intune / SCCM detection)
   .\test-winrar.ps1

   # Completely remove WinRAR
   .\uninstall-winrar.ps1
   ```

> **Note:** If script execution is restricted on your system, allow it for the current session before running:
> ```powershell
> Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope Process
> ```

## ⚠️ Disclaimer
These scripts modify system settings and Windows Registry keys. Always test in a non-production or virtual machine (VM) before deploying across multiple endpoints. Use at your own risk.

## 📄 License
This project is licensed under the **MIT License** — see the [LICENSE](LICENSE) file for details.
