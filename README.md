# Liquid Deck

A Windows 11 top bar and glass control panel with media controls, per-app volume, brightness, and a calculator — built as a [Windhawk](https://windhawk.net) mod.

[![License: GPL-3.0](https://img.shields.io/badge/License-GPL--3.0-blue.svg)](LICENSE)
[![Version](https://img.shields.io/badge/Version-1.11.0-green.svg)](liquid-deck.wh.cpp)
[![Support on Ko-fi](https://img.shields.io/badge/Ko--fi-Support%20me-FF5E5B?logo=kofi&logoColor=white)](https://ko-fi.com/lightshock)

--- 

## Preview
<p align="center">
<img width="1920" height="1080" alt="preview-bar2" src="https://github.com/user-attachments/assets/929dced9-faf7-459d-92d2-8531c0bddd1f" />
</p>
<p align="center">
  <img width="1920" height="1080" alt="Liquid Deck Preview 1" src="https://github.com/user-attachments/assets/9e1bc979-42d9-47e3-87f2-febcecb13df6" />
</p>
<p align="center">
  <img width="1920" height="1080" alt="Liquid Deck Preview 2" src="https://github.com/user-attachments/assets/b37c6c77-2d33-4502-9185-7f61fff2630c" />
</p>
<p align="center">
  <img width="1920" height="1080" alt="Liquid Deck Preview 3" src="https://github.com/user-attachments/assets/c7247e37-302b-4427-a877-3720bbfe3d59" />
</p>

---

## Features

- **Glass Top Bar & Control Panel:** Adjust sound, media playback, and brightness without leaving your current app.
- **Quick Layout & Material Switches:**
  - Use the **grid button** to toggle between *Liquid Deck* and *Classic* layouts.
  - Use the **opposing arrows button** to switch between **live refraction** and **blur**.
  - Quick switches persist until settings reload.
- **Media Controls & Seeking:** Drag the music column to seek, or use the media card when the active player provides a timeline.
- **Brightness Control:** Enable brightness in settings to replace the music column with a brightness slider *(requires a compatible DDC/CI monitor)*.
- **Per-App Volume & Calculator:** Integrated directly into the control panel.
- **Notification Area Support:** Explorer supplies notification area icons when enabled, while the bar itself runs in a dedicated Windhawk process.

---

## Getting Started

> **Important:** Disable the original menu bar and any earlier *Control Bar* builds before enabling **Liquid Deck**, as they occupy the same screen edge.

### Manual Installation
1. Open [`liquid-deck.wh.cpp`](liquid-deck.wh.cpp) and copy the entire source code (or download it from the repository).
2. Open **Windhawk** and click **Create a new mod** (bottom right).
3. Delete the default template code and **paste the entire contents** of `liquid-deck.wh.cpp`.
4. Click **Compile Mod** (left sidebar) and enable it.
5. *(Optional)* Customize the bar and features under the **Settings** tab.

---

## Compatibility

- **OS:** Windows 11
- **Architectures:** `x86` and `x86-64`
- **Target Processes:** `windhawk.exe`, `explorer.exe`

---

## Support

If you enjoy **Liquid Deck** and want to support development, consider buying me a coffee :)

[![ko-fi](https://ko-fi.com/img/githubbutton_sm.svg)](https://ko-fi.com/lightshock)

---

## License

This project is licensed under the **GPL-3.0 License** — see the [LICENSE](LICENSE) file for details.
