# Liquid Deck

A Windows 11 top bar and glass control panel with media controls, per-app volume, brightness, a photo card, calendar, notifications, and a calculator — built as a [Windhawk](https://windhawk.net) mod.

[![License: GPL-3.0](https://img.shields.io/badge/License-GPL--3.0-blue.svg)](LICENSE)
[![Version](https://img.shields.io/badge/Version-1.11.0-green.svg)](liquid-deck.wh.cpp)
[![Support on Ko-fi](https://img.shields.io/badge/Ko--fi-Support%20me-FF5E5B?logo=kofi&logoColor=white)](https://ko-fi.com/lightshock)

--- 

## Preview
<img width="1920" height="1080" alt="preview-deck1" src="https://github.com/user-attachments/assets/9374be6d-e9c3-4769-8a0b-6f4b5cdbbd39" />
<img width="1920" height="1080" alt="preview-classic" src="https://github.com/user-attachments/assets/e7812389-1e17-4dc2-aeb0-78bdfa1f0f1f" />
<img width="1920" height="1080" alt="preview-bar" src="https://github.com/user-attachments/assets/de8ba5cf-c1e7-4677-acc0-c037b7da714c" />

---

## Features

- **Glass Top Bar & Control Panel:** Adjust sound, media playback, and brightness without leaving your current app.
- **Quick Layout & Material Switches:**
  - Use the **grid button** to toggle between *Liquid Deck* and *Classic* layouts.
  - Use the **opposing arrows button** to switch between **live refraction** and **blur**.
  - Quick switches persist until settings reload.
- **Media Controls & Seeking:** Drag the music column to seek, or use the media card when the active player provides a timeline.
- **Photo, Calendar & Notification Cards:** Built-in cards to display photos, check your calendar, and view notifications directly from the panel.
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
