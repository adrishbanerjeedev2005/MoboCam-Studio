# Mobocam Studio

Turn your Android phone into a clean, low-latency **1080p HD Virtual Webcam** for Windows over **USB** or **Wi-Fi** — with a **built-in standalone Virtual Camera driver** (no OBS Studio required) and real-time **AI Portrait Background Blur**.

---

## Features

- **Standalone Virtual Camera (No OBS Required)** — Registers **`Mobocam Virtual Camera`** directly on Windows (32-bit & 64-bit DirectShow drivers bundled inside the single `.exe`) for **Discord, Zoom, Microsoft Teams, Google Meet, browsers, and OBS**.
- **USB & Wi-Fi Streaming** — Connect via **Wi-Fi LAN** (with automatic network discovery) or wired **USB Debugging** for ultra-low latency.
- **AI Portrait Mode Blur** — Powered by embedded **Robust Video Matting (RVM)** neural matting and linear-light optical bokeh for smooth, natural DSLR-style background blur.
- **Battery-Friendly Background App** — The Android app runs without a local screen preview to save battery, reduce heat, and keep streaming smoothly in the background (even with the app minimized).
- **Live Camera Controls from PC** — Switch between **Front / Rear** lenses, toggle **Flashlight**, change resolution (**1080p / 720p / 480p**), rotate, mirror, zoom, adjust brightness, and save snapshots directly from your PC.
- **Single Portable `.exe` + System Tray** — Ships as a single standalone `MobocamStudio.exe` (no loose `.dll` files). Minimizing hides it cleanly into the Windows System Tray while keeping your camera live.

---

## Quick Start (How to Use)

### 1. Install the Apps
1. **Android Phone:** Install **`mobocam.apk`** from the `Release` folder onto your Android phone (Android 7.0+) and grant **Camera** permission when prompted.
2. **Windows PC:** Run **`MobocamStudio.exe`** from the `Release` folder (Windows 10 / 11 64-bit). No installation or extra `.dll` files are needed.

---

### 2. Connect Your Phone to Your PC

#### Option A: Connect via Wi-Fi (Wireless)
1. Connect your Android phone and Windows PC to the **same Wi-Fi network**.
2. Open **mobocam** on your phone — you will see your **Wi-Fi Address** (e.g., `192.168.1.x:5858`).
3. On **Mobocam Studio (PC)**, select your phone from the discovered list in the **Connection** dock (or type the IP address shown on your phone) and click **Connect Wi-Fi**.

#### Option B: Connect via USB Debugging (Wired — Lowest Latency)
1. On your Android phone, open **Settings → About Phone** and tap **Build Number** 7 times to unlock **Developer Options**.
2. Go to **Settings → Developer Options** and enable **USB Debugging**.
3. Plug your phone into your PC with a USB cable and tap **Allow** on the USB Debugging prompt on your phone.
   *(Note: Ensure Android Platform Tools / `adb.exe` is installed on your PC.)*
4. On **Mobocam Studio (PC)**, click **Connect via USB**.

---

### 3. Select the Camera in Discord, Zoom, or Other Apps
1. Make sure Virtual Camera is running in the **Controls** dock (`Virtual Cam: Active` in the bottom-right status bar).
2. Open **Discord**, **Zoom**, **Microsoft Teams**, **Google Meet**, or your browser's video settings.
3. Choose **`Mobocam Virtual Camera`** as your Camera / Video Input device.
   - *Tip:* Mobocam automatically registers the virtual camera for your user account on launch. Click **Register System Driver** in the **Controls** dock if you want system-wide registration across all apps/users.
   - *Tip:* If Discord was already open before your very first run, restart Discord once so it refreshes its camera list.

---

## Using Controls & Background Mode

### On PC (`MobocamStudio.exe`)
- **Camera & Effects Dock:**
  - **Lens:** Switch between Front and Rear phone cameras.
  - **Flash:** Toggle the rear camera LED torch.
  - **Blur Bg:** Enable real-time AI Portrait Mode blur and adjust intensity with the **Portrait Blur** slider (`5%–100%`).
  - **Rotate / Mirror:** Rotate the feed in `90°` steps or flip horizontally.
  - **1080p / 720p / 480p:** Change capture resolution on the fly.
  - **Zoom / Brightness / Stream Quality:** Fine-tune framing, exposure offset, and JPEG stream bitrate.
- **Minimize to System Tray:**
  - Clicking **Minimize (`_`)** hides Mobocam Studio into the Windows hidden System Tray while keeping your Virtual Camera streaming at full FPS.
  - **Left-click** the tray icon to restore the window, or **right-click** it to toggle Virtual Camera, Portrait Blur, or quit.
  - Clicking **`X`** closes the app completely.

### On Android (`mobocam.apk`)
- Tap **Run in Background** to minimize the app while continuing to stream to your PC.
- Tap **Stop Stream & Exit** (or tap **Stop** on the Android notification) when you are done using the camera.

---

## Repository Structure

```text
mobocam/
├── MobocamStudio/       # Windows PC app & DirectShow Virtual Camera engine (WPF / .NET 10)
├── MobocamAndroid/      # Android background Camera2 transmitter app (.NET 10 Android)
├── Release/
│   ├── MobocamStudio.exe  # Single standalone portable Windows executable
│   └── mobocam.apk        # Signed Android installer package
└── build.bat            # Automated release build script for both EXE and APK
```

---

## Building from Source

### Prerequisites
- [.NET 10 SDK](https://dotnet.microsoft.com/) on Windows
- `.NET Android` workload installed:
  ```powershell
  dotnet workload install android
  ```

### Build Both PC `.exe` & Android `.apk`
Run the included build script from the repository root:

```bat
build.bat
```

This compiles and outputs:
- `Release\MobocamStudio.exe` *(self-contained single-file Windows x64 executable)*
- `Release\mobocam.apk` *(signed Android release APK)*
