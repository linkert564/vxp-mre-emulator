<p align="center">
  <img src="https://img.shields.io/badge/VXP%20MRE-Emulator-2563EB?style=for-the-badge&labelColor=071528&logo=android&logoColor=white" width="560" alt="VXP MRE Emulator">
</p>

<p align="center">
  <a href="https://share.google/KN77MtOVuLrVIawgh">
    <img src="https://github.com/user-attachments/assets/3cfe27d0-ac77-4c90-a096-70600bedada8" width="182" height="40" alt="btn-shadow-blue (6)">
  </a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Status-Online-3B82F6?style=for-the-badge&logo=statuspage&logoColor=white" alt="Status">
  <img src="https://img.shields.io/badge/Format-.vxp-2563EB?style=for-the-badge&logo=files&logoColor=white" alt="Format">
  <img src="https://img.shields.io/badge/Runtime-MRE_1.0_%7C_2.0_%7C_3.0-1D4ED8?style=for-the-badge&logo=arm&logoColor=white" alt="Runtime">
  <img src="https://img.shields.io/badge/Platform-Android_%7C_Desktop-93C5FD?style=for-the-badge&logo=windows&logoColor=black" alt="Platform">
</p>

---

## 📌 What It Is

**VXP MRE Emulator** is a compatibility layer that lets you run old MediaTek feature-phone applications and games on modern hardware. VXP apps target the **MRE (Mobile Runtime Environment)** — a compact runtime found on countless budget phones from the late 2000s and early 2010s — and this emulator recreates the environment they expect: an ARM execution core, the MRE API set, virtual screen profiles, keypad input, and audio.

Drop a `.vxp` file into the emulator, pick a device profile, and the app starts on a contemporary screen with scaled graphics and remapped controls. It is built for nostalgia, preservation, and testing — no phone firmware required.

---

## 👥 Who It's Built For

| Role | What they do with it |
| --- | --- |
| **Retro mobile gamer** | Revives feature-phone Java-era and VXP games on a modern device. |
| **Preservationist** | Archives and tests old MRE applications before hardware disappears. |
| **App developer** | Checks VXP builds against multiple MRE runtime versions. |
| **Collector** | Manages a library of `.vxp` apps with icons, metadata, and saves. |
| **Emulation enthusiast** | Studies ARM runtime compatibility and mobile API behavior. |

---

## ⚙️ Workflow — From `.vxp` File to Game On

1. **Download the emulator** from the button at the top or bottom of this page.
2. **Import an app** — select a `.vxp` file or drop it onto the window.
3. **Pick a profile** — choose resolution (240×320, 240×400, 320×240) and MRE version.
4. **Map controls** — assign keypad buttons to keyboard keys, gamepad, or touch.
5. **Run** — start the app with configurable scaling and audio.
6. **Save** — create save states and memory-card backups at any moment.
7. **Tune** — adjust frame skip, sound, and CPU speed per application.

---

## 🔥 Core Features

- **VXP Loader** — opens `.vxp` packages directly, with metadata parsing.
- **MRE API Layer** — implements MRE 1.0, 2.0, and 3.0 runtime calls.
- **ARM Execution Core** — interprets the app's native ARM code without firmware.
- **Device Profiles** — screen resolutions, keypads, and memory layouts for classic phone models.
- **Display Scaling** — nearest, bilinear, and sharp filters with aspect-ratio lock.
- **Input Mapping** — virtual keypad, keyboard bindings, and gamepad support.
- **Touch Controls** — optional on-screen D-pad and soft keys for mobile devices.
- **Audio Backend** — plays MRE sound formats with adjustable sample rate.
- **Save States** — snapshot and restore execution instantly.
- **Memory Card Emulation** — per-app file storage for saves and settings.
- **App Library** — grid of installed VXP apps with icons and last-played times.
- **Fast-Forward & Frame Skip** — speeds through cutscenes and long menus.
- **Per-App Profiles** — separate settings for each game or utility.
- **Performance HUD** — FPS, frame time, and memory usage overlay.
- **Offline First** — no account, no ads, no network required.

<img width="1672" height="941" alt="2d24359a-9489-4402-b8ad-849f0864a857" src="https://github.com/user-attachments/assets/c6f69f07-905b-43a1-a26e-5744827a95bb" />

---

## 🧠 Why It Works

> **Run the app, skip the firmware.** VXP software expects an MRE runtime, not a full phone — providing only that runtime is enough for most apps.

> **Profiles reproduce the original canvas.** Nine of ten VXP apps draw for a fixed phone resolution; scaling from that original frame keeps UI layouts intact.

> **Per-app settings solve variety.** Old apps vary wildly in behavior — separate frame-skip, sound, and control settings keep each one playable.

> **Save states make retro gaming tolerable.** Instant snapshots remove the frustration of starting over after a phone-turned-modern emulator crash.

---

## 🏗️ Architecture

```
┌──────────────────────────┐
│  VXP Package (.vxp)      │
└────────────┬─────────────┘
             ▼
┌──────────────────────────┐     ┌──────────────────────┐
│  Loader & Resource Cache │────►│  ARM Execution Core  │
└──────────────────────────┘     └──────────┬───────────┘
                                            ▼
                                 ┌──────────────────────┐
                                 │  MRE API Shim        │
                                 │  ui · events · audio │
                                 │  storage · timing    │
                                 └──────────┬───────────┘
                                            ▼
┌───────────────────────────────────────────────────────┐
│  Host Platform — Android · Windows · Linux · macOS     │
│  display · input · sound · files                       │
└───────────────────────────────────────────────────────┘
```

---

## 🏗️ Project Layout

```
vxp-mre-emulator/
├── src/
│   ├── core/             # loader, profiles, execution loop
│   ├── arm/              # ARM interpreter and memory model
│   ├── mre/              # runtime API implementation
│   ├── ui/               # library, settings, virtual keypad
│   └── platform/         # display, audio, input, storage
├── profiles/             # device definitions (resolution, keypad)
├── docs/                 # API coverage tables
└── assets/               # icons and fonts for the library UI
```

---

## 🚀 Quick Start

### ⬇️ Download from the button

The button at the top of this page (and the one at the bottom) links straight to the download — one click and the archive is yours, no forms or build steps.

1. **Click the download button** — the archive starts immediately.
2. **Install or extract** the emulator for your platform.
3. **Import a `.vxp` file** and start playing.

### First launch

1. Open **VXP MRE Emulator**.
2. Choose **Add App** and pick a `.vxp` file.
3. Select a **device profile** — for example `240×320, MRE 2.0`.
4. Open **Input Mapping** and assign keys or connect a gamepad.
5. Press **Run**.

### Suggested key mapping

| Phone key | Keyboard |
| --- | --- |
| Navigate / D-pad | Arrow keys |
| Center / OK | `Enter` |
| Soft Left | `Q` |
| Soft Right | `E` |
| Numeric keypad | Number row |
| `*` / `#` | `Z` / `X` |

### Per-app settings example

```json
{
  "profile": "240x320-mre2",
  "scaling": "bilinear",
  "frameSkip": 1,
  "audio": true,
  "virtualKeypad": false,
  "fastForward": "hold-tab",
  "input": {
    "confirm": "Enter",
    "softLeft": "Q",
    "softRight": "E"
  }
}
```

---

## 💻 Requirements

| Component | Minimum | Recommended |
| --- | --- | --- |
| **OS** | Android 8 / Windows 10 / Ubuntu 20.04 | Android 13 / Windows 11 / Ubuntu 22.04 |
| **CPU** | Dual-core 1.5 GHz | Quad-core 2.0 GHz+ |
| **RAM** | 1 GB | 4 GB+ |
| **Storage** | 50 MB | 500 MB for app library and saves |
| **Graphics** | OpenGL ES 2.0 | OpenGL ES 3.0 |
| **Input** | Touchscreen or keyboard | Gamepad (optional) |

---

## 🧠 Pro Tips

- 📐 Start with the original resolution before trying scaled modes; UI hitboxes stay accurate.
- 💾 Make a save state after the menu loads — many VXP games only save on exit.
- ⚡ Use frame skip `1` on slower devices; increase only if audio stutters.
- 🎮 Map soft keys to `Q` and `E` — that's where most MRE menus live.
- 🗂️ Keep one folder of `.vxp` files with clean names; the library grid shows icons from metadata.
- 🧪 If an app shows a blank screen, switch MRE version profile (1.0 ↔ 2.0) before assuming it's broken.
- 🔊 Overlapping audio glitches are usually the sample rate; try 22050 Hz.

---

## ❓ FAQ

**Where do I get `.vxp` files?**
The emulator does not bundle apps. You supply your own files — for example, dumps from phones you own or apps distributed by their developers.

**Does the emulator include MediaTek firmware or BIOS files?**
No — it implements only the runtime the apps call.

**Can it run Java (J2ME) games?**
No — VXP and J2ME are different platforms. This emulator targets the MRE runtime only.

**Does it support network features of old apps?**
Some apps rely on online services that no longer exist; the emulator focuses on offline functionality.

**Can I use a gamepad?**
Yes — standard Bluetooth or USB controllers map to the phone keypad.

**Does it work offline?**
Yes — the emulator and your library require no internet connection.

---

## 🗺️ Roadmap

- [ ] More MRE 3.0 API coverage
- [ ] Shader-based CRT and LCD filters
- [ ] Cheat-patch and memory editor panel
- [ ] Batch import with metadata fetch
- [ ] Cloud-free library backup format

---

<p align="center">
  <a href="https://share.google/KN77MtOVuLrVIawgh">
    <img src="https://github.com/user-attachments/assets/3cfe27d0-ac77-4c90-a096-70600bedada8" width="182" height="40" alt="btn-shadow-blue (6)">
  </a>
</p>

<p align="center">
  <b>⭐ Old VXP apps, new screens.</b><br>
  <i>Import. Map. Run. Save.</i>
</p>