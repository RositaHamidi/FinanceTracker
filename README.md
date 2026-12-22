# FinanceTracker

A personal finance tracking application for **Windows** and **Linux (Ubuntu)**, available in both Command-Line Interface (CLI) and Graphical User Interface (GUI) versions.

## Supported Platforms

* **Windows** (Windows 10 / 11)
* **Linux** (Ubuntu `x86_64` / `amd64`)

---

## Releases Overview

Download the version that best fits your workflow from the [Releases](https://github.com "RositaHamidi FinanceTracker Releases") page:

| Version | Interface | Setup Type | Files |
| :--- | :--- | :--- | :--- |
| **`gui-v2.0.0`** *(Latest)* | GUI | Standalone (No install) | `PersonalFinance-GUI-2.0.0.exe`<br>`PersonalFinance-GUI-2.0.0-x86_64.AppImage` |
| **`gui-v1.0.6`** | GUI | Installer | `PersonalFinance-GUI-Setup-1.0.6.exe`<br>`personalfinance-gui_1.0.6_amd64.deb` |
| **`v1.0.0`** | CLI | Installer + Terminal | `PersonalFinance-windows-setup-1.0.0.exe`<br>`personalfinance_1.0.0_amd64.deb` |

---

## Installation & Usage

### 1. GUI Release `gui-v2.0.0` (Standalone App — Recommended)
No installation is required for this version. Go to the [Releases](https://github.com "RositaHamidi FinanceTracker Releases") page, expand **Assets** under **`gui-v2.0.0`**, and follow the steps for your OS:

* **Windows:**
  1. Download **`PersonalFinance-GUI-2.0.0.exe`**.
  2. Double-click the file to launch the app directly.

* **Ubuntu:**
  1. Download **`PersonalFinance-GUI-2.0.0-x86_64.AppImage`**.
  2. Open your terminal in the download folder, make the AppImage executable, and run it:
     ```bash
     chmod +x PersonalFinance-GUI-2.0.0-x86_64.AppImage
     ./PersonalFinance-GUI-2.0.0-x86_64.AppImage
     ```

---

### 2. GUI Release `gui-v1.0.6` (Installable App) (Under Developement)
This version installs the desktop application onto your system. Expand **Assets** under the GUI release on the [Releases](https://github.com "RositaHamidi FinanceTracker Releases") page and follow the steps for your OS:

* **Windows:**
  1. Download **`PersonalFinance-GUI-Setup-1.0.6.exe`**.
  2. Double-click the installer and follow the setup wizard.
  3. Launch **PersonalFinance** from your Start Menu or desktop shortcut.

* **Ubuntu:**
  1. Download **`personalfinance-gui_1.0.6_amd64.deb`**.
  2. Open your terminal in the download folder and install the package:
     ```bash
     sudo apt install ./personalfinance-gui_1.0.6_amd64.deb
     ```
  3. Launch **PersonalFinance** from your Ubuntu Applications menu.

---

### 3. `v1.0.0` (Terminal CLI)
This version installs the command-line tool so you can run it from your terminal. Expand **Assets** under **`v1.0.0`** on the [Releases](https://github.com "RositaHamidi FinanceTracker Releases") page and follow the steps for your OS:

* **Windows:**
  1. Download **`PersonalFinance-windows-setup-1.0.0.exe`** and run the installer.
  2. Open **Command Prompt** or **PowerShell** and start the CLI:
     ```cmd
     PersonalFinance
     ```

* **Ubuntu:**
  1. Download **`personalfinance_1.0.0_amd64.deb`**.
  2. Open your terminal in the download folder and install the package:
     ```bash
     sudo apt install ./personalfinance_1.0.0_amd64.deb
     ```
  3. Run the CLI from anywhere in your terminal:
     ```bash
     PersonalFinance
     ```
