# VRChat Video Players on Linux

> **Overview:** A completely distro-agnostic guide to getting VRChat Video Players (AVPro, RTSP, H.264 streams) functioning flawlessly on Linux. No distro-specific patches or workarounds needed!

## 📋 Prerequisites

Before starting, ensure you have the following:
*   [ ] VRChat installed via Steam.
*   [ ] **ProtonPlus** (or ProtonUp-Qt) installed on your system to manage custom Proton versions.

---

## 📸 End Result
*Enjoying movie worlds, VRCDN streams, and standard video players in VRChat without freezing, memory leaks, or black screens.*

![Working Player in Popcorn Palace](./images/crabrave.png)

---

## 🛠️ Implementation Steps

### 1. Install Proton-RTSP
AVPro-based video players have historically struggled under standard Proton. To fix this, you need a specific custom Proton build:
1. Open **ProtonPlus**.
2. Search for and install **Proton-RTSP** (this build contains extra fixes for Wine's Windows Media Foundation implementation that AVPro uses).
3. Restart Steam if it was already open.
4. Right-click VRChat in Steam -> **Properties** -> **Compatibility** -> Check the box and force the use of the **Proton-RTSP** version you just downloaded.

### 2. Configure Launch Options
We need to pass specific environment variables and arguments to force Wayland compatibility, unlock the right DLLs, and enable hardware decoding.

In Steam, right-click VRChat -> **Properties** -> **General**, and paste the following exactly into the **Launch Options**:

```bash
WINEDLLOVERRIDES="iyuv_32=" PROTON_ENABLE_WAYLAND=1 %command% --enable-avpro-in-proton --enable-hw-video-decoding
```

### 3. Unlock H.264
Run the following command in your terminal to ensure the Steam client has the proper hooks unlocked for H.264 video decoding:

```bash
steam steam://unlockh264/
```

### 4. Profit
Load into a world, test a video player, and enjoy the show! 🍿

---

## 🐛 Troubleshooting & Known Issues

| Symptom / Error | Root Cause | Solution |
| :--- | :--- | :--- |
| *Video player remains completely black* | Incorrect Proton version | Double-check that Steam actually applied **Proton-RTSP** in the Compatibility tab. |
| *Live streams (VRCDN) fail to load* | AVPro sync issue | Sometimes live RTSP streams require 1 or more manual re-syncs to start. Just click the "resync/reload" button on the video player in the world. |

---
⬅️ **[Return to Main Navigation](../../../README.md)**
