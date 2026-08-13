# SteamVR Installation & Setup

> **Overview:** Initial installation steps for getting SteamVR running on Linux, including necessary capabilities configuration and currently tracked bugs.

## 📋 Prerequisites

Before starting, ensure you have the following:
*   [ ] Steam Client installed.
*   [ ] A compatible VR headset.

---

## 🛠️ Implementation Steps

### 1. Client Configuration
1. Set the **Steam Client** to Beta Channels *(optional but highly recommended for the new UI redesign)*.
2. Set **SteamVR** to Beta Channels in its properties.

### 2. Installation & First Launch
1. Install SteamVR through your Steam library.
2. Launch SteamVR for the first time.
3. It will prompt: *"SteamVR requires superuser access to finish setup. Proceed?"* Click **Yes**.

> **Note:** If you accidentally clicked "No", close SteamVR and run the following command in your terminal to manually grant the necessary permissions:

```bash
sudo setcap CAP_SYS_NICE=eip ~/.local/share/Steam/steamapps/common/SteamVR/bin/linux64/vrcompositor-launcher
```

### 3. Finalize
1. **Restart your PC** to ensure all permissions and compositors apply correctly.

---

## 🐛 Troubleshooting & Known Issues

*Current as of 13 August 2026*

| Symptom / Error | Root Cause | Solution |
| :--- | :--- | :--- |
| *Desktop view is a black screen with a cursor* | SteamVR relies on XWayland instead of native Wayland for desktop capture. | No known fixes are available at the moment. |
| *SteamVR fails/crashes when headset sleeps or disconnects* | Temporary network drops or sleep modes on Standalone headsets break the compositor session. | Restart SteamVR. Close it out normally instead of force-restarting, then launch it manually again. |

---
⬅️ **[Return to Main Navigation](../../../README.md)**
