# Mobocam Studio
![image alt](https://i.ibb.co/Kxm275Fs/Screenshot-2026-11-30-023917.png)
Turn your Android phone into a clean, low-latency **1080p HD Virtual Webcam** for Windows over **Wi-Fi** or **USB** — with a **built-in standalone Virtual Camera** (no OBS Studio required) and real-time **AI Portrait Background Blur**.

---

## Downloads

| Platform | File | Requirements |
| :--- | :--- | :--- |
| **Windows PC** | **`MobocamStudio.exe`** | Windows 10 / 11 (64-bit) — Single portable `.exe`, no installer needed |
| **Android Phone** | **`mobocam.apk`** | Android 7.0+ |

---

## Features

- **Standalone Virtual Camera (No OBS Needed)** — Built-in **`Mobocam Virtual Camera`** works out of the box in **Discord, Zoom, Microsoft Teams, Google Meet, Chrome, OBS**, and any webcam app.
- **Wireless Wi-Fi & Wired USB Modes** — Stream wirelessly over **Wi-Fi** (with automatic phone discovery) or connect via **USB Debugging** for ultra-low latency.
- **AI Portrait Background Blur** — Smooth, DSLR-style Portrait Mode depth-of-field blur powered by neural video matting.
- **Battery-Friendly Background Streaming** — Streams smoothly from your phone in the background without wasting battery on a phone screen preview.
- **Full Remote Controls on PC** — Switch **Front / Rear** camera, toggle **Flashlight**, change resolution (**1080p / 720p / 480p**), rotate, mirror, zoom, adjust brightness, and save snapshots directly from your PC.
- **Minimize to System Tray** — Minimizing `MobocamStudio.exe` hides it cleanly into the Windows System Tray while keeping your virtual camera live.

---

## How to Use

### Step 1 — Install & Launch
1. Transfer and install **`mobocam.apk`** on your Android phone, open it, and tap **Allow Camera** when prompted.
2. Download and run **`MobocamStudio.exe`** on your Windows PC.

---

### Step 2 — Connect Your Phone

#### Option A: Via Wi-Fi (Wireless — Easiest)
1. Connect both your Android phone and Windows PC to the **same Wi-Fi network**.
2. Open **mobocam** on your phone to see its **Wi-Fi Address** (for example, `192.168.1.x:5858`).
3. In **Mobocam Studio** on your PC, click your phone in the discovered list under **Connection** (or enter the IP address shown on your phone) and click **Connect Wi-Fi**.

#### Option B: Via USB Cable (Wired — Lowest Latency)
1. On your Android phone, go to **Settings → About Phone** and tap **Build Number** 7 times to unlock **Developer Options**.
2. Open **Settings → Developer Options** and turn on **USB Debugging**.
3. Plug your phone into your PC using a USB cable and tap **Allow** on the USB Debugging prompt on your phone.
   *(Note: Requires Android `adb` / Platform Tools on your PC if not already installed.)*
4. In **Mobocam Studio** on your PC, click **Connect via USB**.

---

### Step 3 — Use in Discord, Zoom, Teams, or Browser
1. Confirm **`Virtual Cam: Active`** is shown in the bottom-right corner of Mobocam Studio.
2. Open **Discord**, **Zoom**, **Microsoft Teams**, **Google Meet**, or your browser's camera settings.
3. Select **`Mobocam Virtual Camera`** as your camera input.
   - *Note:* If Discord or your browser was already open before launching Mobocam Studio for the very first time, restart that app once so it detects the new virtual camera.
   - *Optional:* Click **Register System Driver** in the **Controls** panel if an administrator-elevated app needs system-wide camera access.

---

## Controls & Tips

### PC Controls (`MobocamStudio.exe`)
- **Lens / Flash:** Switch between Front and Rear phone cameras or toggle the rear LED flashlight.
- **Blur Bg & Portrait Blur Slider:** Turn on AI Portrait Mode background blur and adjust blur depth (`5%–100%`).
- **Rotate / Mirror:** Rotate video in `90°` increments or flip horizontally.
- **1080p / 720p / 480p:** Switch streaming resolution live.
- **Zoom / Brightness / Stream Quality:** Crop-zoom into frame, adjust brightness, or tune stream bitrate.
- **System Tray Mode:**
  - Click **Minimize (`_`)** to hide Mobocam Studio into the Windows hidden System Tray while keeping your webcam active.
  - **Left-click** the tray icon to reopen the window, or **right-click** it to toggle Virtual Camera, Portrait Blur, or quit.
  - Click **`X`** to close Mobocam Studio completely.

### Phone Controls (`mobocam.apk`)
- **Run in Background:** Minimizes the Android app while keeping the camera stream active in the background.
- **Stop Stream & Exit:** Stops the camera transmitter and closes the app (you can also tap **Stop** directly from the Android notification bar).

---

## Troubleshooting

- **Camera not showing in Discord?**
  Make sure **`Mobocam Virtual Camera`** is selected in Discord's *Voice & Video* settings and restart Discord once after your first launch. Click **Register System Driver** in Mobocam Studio if needed.
- **Wi-Fi connection not finding phone?**
  Verify both devices are on the same local Wi-Fi network (not Guest Wi-Fi with client isolation) and type the exact `IP:5858` shown on the phone app.
- **Windows SmartScreen prompt on first launch?**
  Because `MobocamStudio.exe` is an unsigned standalone executable, click **More info → Run anyway** if Windows Defender SmartScreen prompts on first open.
