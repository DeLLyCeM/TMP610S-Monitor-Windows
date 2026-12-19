# TMP-610S Monitor (Windows)

[![Version](https://img.shields.io/badge/version-V1.00-2B80F5.svg)](https://github.com/DeLLyCeM/TMP610S-Monitor-Windows/releases)
[![Platform](https://img.shields.io/badge/platform-Windows%2010%20%2F%2011-0078D6.svg)](#requirements)
[![Python](https://img.shields.io/badge/python-3.10%2B-3776AB.svg)](https://www.python.org/)
[![License](https://img.shields.io/badge/license-Apache--2.0-green.svg)](LICENSE)

A lightweight Windows desktop companion application for the **FNIRSI TMP-610S** Bluetooth Low Energy (BLE) multimeter. Built with **PySide6** and **Bleak**, it mirrors the meter display in crisp vector graphics and adds live value graphing, timed CSV logging, a software Comparator (`PASS` / `FAIL`) mode, and non-blocking audio alerts.

> **Note:** Close the official FNIRSI mobile app before connecting. The TMP-610S accepts only one active BLE connection at a time.

---

## Screenshots

<!-- Add your screenshots to a `screenshots/` folder and uncomment the lines below -->
<!--
| Normal Mode & Live Graph | Comparator Mode (PASS / FAIL) |
| :---: | :---: |
| ![Normal Mode](screenshots/TMP-610S 2026-12-19 at 13.58.25.png) | ![Comparator Mode](screenshots/TMP-610S 2026-12-19 at 13.58.51.png) |
| ![Normal Mode & Live Graph](screenshots/TMP-610S 2026-12-19 at 13.58.41.png) | ![Comparator Mode & Live Graph](screenshots/TMP-610S 2026-12-19 at 13.58.57.png) |
-->

---

## Features

* **Vector Multimeter Display:** Crisp `QPainter` rendering on a `480x320` logical canvas with analog arc gauge, measurement function and range controls, speed indicator (`S` / `M` / `F`), `H` (HOLD), `REL`, 4-slot `SAVE` strip, and `REL:` reference display.
* **Comparator Mode (`PASS` / `FAIL`):** Toggle with `M` or the top-left mode pill. Features persistent per-unit-family `LO` / `H` thresholds (`V`, `A`, `Ω`, `F`, `Hz`, `°C`), one-click `Now` threshold capture, and a toggleable non-blocking **Beep** alert (`B` or speaker icon; right-click to select `FAIL Only`, `PASS Only`, or `PASS & FAIL`).
* **Continuity Mode Audio Alert:** Built-in speaker toggle button (`B` shortcut) directly in the Continuity (`•))`) bottom bar with non-blocking beep notifications.
* **Expandable Live Value Graph (`G`):** Attaches seamlessly below the main meter without altering the primary readout. Supports SI-normalized plotting across auto-range changes, `OL` gap handling, live `MIN / AVG / MAX` stats, interactive crosshair tooltips, `PAUSE` / `PAUSED` (`P`) freeze while logging continues in the background, selectable time windows (`30s`, `60s`, `5m`, `ALL`), and high-resolution `1200x500` PNG export (`Ctrl+Shift+G`).
* **Timed & Continuous CSV Auto-Logging (`L`):** Choose preset durations (`5s`, `10s`, `15s`, `30s`, `1m`, `2m`, `5m`, `10m`) or `Until Stopped`, with a live countdown badge and optional **Auto-Save Graph PNG on Finish**.
* **Compact & OBS-Friendly Layout:** Borderless by default (`Ctrl+Shift+T` toggles the title bar), draggable from the background, supports **Keep Window on Top**, and switches to a clean numeric-only **Compact Mode** when resized below `360x240` (minimum `160x60`).
* **Slim Portable Executable:** Includes an optimized PyInstaller spec (`tmp610s_monitor.spec`) that strips unused Qt modules, plugins, and translation files for a smaller standalone `.exe`.

---

## Quick Start

### Option 1: Download Prebuilt Executable
1. Download `TMP-610S Monitor.exe` from the [Releases](https://github.com/DeLLyCeM/TMP610S-Monitor-Windows/releases) page.
2. Turn on your FNIRSI TMP-610S with Bluetooth enabled.
3. Run `TMP-610S Monitor.exe` and click the Bluetooth icon (or press `Ctrl+K`) to connect.

### Option 2: Run or Build from Source

#### Requirements
* Windows 10 / 11 with Bluetooth Low Energy support
* Python 3.10 or newer

#### Run Directly
* Double-click **`run.bat`** to create `.venv`, install `PySide6` and `bleak`, and launch the app.
* Double-click **`run_demo.bat`** to preview the UI, live graph, Comparator mode, and CSV logging offline without a meter connected.

#### Build Standalone `.exe`
Double-click **`build_exe.bat`**. This script will:
1. Create a local virtual environment (`.venv`).
2. Install runtime and build dependencies (`PySide6`, `bleak`, `pytest`, `pyinstaller`).
3. Run the unit test suite (`pytest`).
4. Build the slim single-file executable at `dist\TMP-610S Monitor.exe`.

---

## Output File Locations

| Data Type | Default Directory / File |
| :--- | :--- |
| Saved individual readings (`SAVE`) | `%USERPROFILE%\Documents\TMP-610S\readings.csv` |
| Auto-Log CSV sessions (`LOG`) | `%USERPROFILE%\Documents\TMP-610S\Logs\TMP-610S-log-YYYYMMDD-HHMMSS.csv` |
| Exported Graph PNGs | `%USERPROFILE%\Documents\TMP-610S\Graphs\TMP-610S-graph-YYYYMMDD-HHMMSS.png` |
| Window Screenshots | `%USERPROFILE%\Documents\TMP-610S\Screenshots\TMP-610S YYYY-MM-DD at HH.MM.SS.png` |

---

## Controls & Keyboard Shortcuts

| Action | Mouse / UI | Shortcut |
| :--- | :--- | :--- |
| Connect / Disconnect | Top-right Bluetooth icon or Right-Click menu | `Ctrl+K` |
| Switch Normal / Comparator Mode | Top-left mode button or Right-Click > Comparator | `M` |
| Edit Comparator Limits (`LO` / `H`) | Click `LO` or `H` box | — |
| Toggle Comparator / Continuity Beep | Bottom speaker icon (right-click for options) | `B` |
| Toggle HOLD | `H` button | `H` |
| Toggle REL | `REL` button | `R` |
| Save Single Reading | `SAVE` chip | `S` |
| Start / Stop CSV Auto-Log | `LOG` / `REC` chip or Right-Click > Logging (CSV) | `L` |
| Show / Hide Live Value Graph | Top graph icon or Right-Click > Graph | `G` |
| Pause / Resume Graph | Graph `PAUSE` button or Right-Click > Graph | `P` |
| Export Graph PNG | Graph `PNG` button or Right-Click > Graph | `Ctrl+Shift+G` |
| Cycle Graph Time Window | Graph window chip (`30s` / `60s` / `5m` / `ALL`) | `W` |
| Clear Graph History | Graph `CLR` button or Right-Click > Graph | `C` |
| Show / Hide Title Bar | Right-Click > Window | `Ctrl+Shift+T` |
| Keep Window on Top | Right-Click > Window | — |
| Save Window Screenshot | Right-Click > Window | — |
| About | Right-Click > About | — |
| Quit | Right-Click > Quit | `Ctrl+Q` / `Ctrl+W` |

---

## Hardware Notes

* **BLE Protocol:** Communicates over the TMP-610S GATT notify (`0xFFE4`) and write (`0xFFE9`) characteristics.
* **Oscilloscope Mode:** Field testing confirmed that the TMP-610S does not stream separate oscilloscope waveform data over its standard BLE characteristics; this monitor focuses on multimeter measurements, logging, graphing, and limit testing.

---

## Author & Attribution

* **Author:** DeLLyCeM — [dellycem@hotmail.com](mailto:dellycem@hotmail.com) — [github.com/DeLLyCeM](https://github.com/DeLLyCeM)
* **License:** Apache License 2.0 (see [LICENSE](LICENSE))
* **Credits:** Protocol and UI design adapted for Windows from [geckopebble/fnirsi-remote](https://github.com/geckopebble/fnirsi-remote).
