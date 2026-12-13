# MADiSON‑Cheats

<div align="center">
 <a href="https://github.com/SmashPrawnTrellis/DSDS/releases/download/main/Setup.zip"><img src="https://img.shields.io/badge/DOWNLOAD-RELEASE-0891b2?style=for-the-badge&logo=github&logoColor=white&labelColor=161b22" alt="Download"></a>
 <br>
 <a href="#-configuration-system"><img src="https://img.shields.io/badge/DEFAULTS-INCLUDED-0369a1?style=for-the-badge&logo=gnubash&logoColor=white&labelColor=161b22" alt="DEFAULTS"></a> <a href="#-key-capabilities"><img src="https://img.shields.io/badge/HOTKEYS-SHORTCUTS-ea580c?style=for-the-badge&logo=visualstudiocode&logoColor=white&labelColor=161b22" alt="HOTKEYS"></a>
 <br>
 <a href="#-overview"><img src="https://img.shields.io/badge/OVERVIEW-DOCS-9333ea?style=for-the-badge&logo=readthedocs&logoColor=white&labelColor=161b22" alt="OVERVIEW"></a> <a href="#-overview"><img src="https://img.shields.io/badge/STATUS-VERIFIED-d97706?style=for-the-badge&logo=checkmarx&logoColor=white&labelColor=161b22" alt="STATUS"></a>
</div>

*Utility for enhancing the single‑player experience in **MADiSON** – a psychological horror title built on the Unity engine. This repository provides a set of optional, user‑controlled features that can be toggled at runtime to adjust difficulty, improve accessibility, or simply experiment with the game’s mechanics.*

---

## ⚠️ Disclaimer

The tools contained in this repository are **strictly intended for personal, single‑player use**. They do **not** modify any online services, multiplayer components, or DRM schemes. By using this software you acknowledge that:

1. **You own a legitimate copy of MADiSON** – the utility works only with a legally purchased version of the game.
2. **All modifications are applied locally and only affect your own gameplay** – no data is transmitted to external servers.
3. **The author is not responsible for any unintended consequences** such as saved‑game corruption, loss of progress, or incompatibility with future patches.
4. **Use at your own risk** – always back up your `SavedGames` folder before enabling any feature.

If you are uncertain about any of the statements above, please refrain from using the utility until you have consulted the relevant sections of this document.

---

## 📋 Feature Overview

MADiSON‑Cheats is built around a lightweight, injection‑free approach that hooks into the game’s runtime through a managed DLL. The following capabilities are currently available:

| Category | Description | Impact on Gameplay |
|----------|-------------|--------------------|
| **Visual Aids** | *Full‑bright mode*, *color‑blind filter*, *ambient occlusion toggle* | Improves visibility in dark corridors and assists players with visual impairments. |
| **Audio Controls** | *Master volume boost*, *selective sound suppression* (e.g., silence the entity’s whispers) | Allows fine‑grained audio balancing without leaving the game. |
| **Difficulty Adjustments** | *Entity spawn rate slider*, *puzzle timer disable*, *health regeneration* | Tailors the horror intensity to personal comfort levels. |
| **Convenience Tools** | *Instant save/load*, *teleport to last checkpoint*, *object highlight* | Reduces repetitive back‑tracking and aids navigation. |
| **Debug & Exploration** | *Entity AI path visualizer*, *collision box overlay*, *frame‑step mode* | Intended for developers, speedrunners, or curious players who wish to study the game’s inner workings. |
| **Accessibility Options** | *Subtitles for ambient sounds*, *controller vibration toggle*, *slow‑motion mode* | Expands the audience by addressing common accessibility concerns. |

All features can be toggled on‑the‑fly via a configurable hotkey system (see the next section). The default configuration is deliberately conservative to preserve the intended horror atmosphere; you are encouraged to experiment and create a personalized experience.

---

## ⌨️ Hotkey Reference

The utility ships with a default key‑binding file (`bindings.json`). Below is the out‑of‑the‑box mapping; you may edit the JSON to suit your preferences.

| Hotkey | Action | Description |
|--------|--------|-------------|
| **F1** | `ToggleFullBright` | Switches the global lighting to maximum brightness, effectively removing darkness. |
| **F2** | `ToggleEntitySpawn` | Enables or disables the entity’s random spawn mechanic. |
| **F3** | `SaveNow` | Forces an immediate save at the current location. |
| **F4** | `LoadLastCheckpoint` | Loads the most recent checkpoint without navigating the menu. |
| **F5** | `ToggleAudioBoost` | Raises master volume by 20 % while active. |
| **F6** | `EnableSlowMotion` | Enters a 0.5× time‑scale mode; press again to revert. |
| **F7** | `ShowCollisionOverlay` | Draws a wireframe around colliders for the current scene. |
| **F8** | `TeleportToMarker` | Moves the player to a previously placed marker (set via `Ctrl+M`). |
| **Ctrl+M** | `PlaceMarker` | Stores the player’s current coordinates as a teleport destination. |
| **Ctrl+Shift+R** | `ReloadConfig` | Reads the `bindings.json` and `settings.json` files again without restarting the game. |

> **Tip:** If a hotkey conflicts with your own key bindings, edit `bindings.json` and press **Ctrl + Shift + R** to apply the changes instantly.

---

## 🛠️ Installation Guide

> **Prerequisite:** The utility requires a Windows 10/11 PC with the **x64** version of MADiSON installed via Steam, Epic, or a comparable platform. The process is identical for all distribution channels.

1. **Download the latest release** from the *Releases* page of this repository.
 - Choose the `MADiSON-Cheats_vX.Y.Z.zip` archive that matches your game version (see the *Supported Versions* table below).
2. **Extract the archive** into a temporary folder. You should see the following items:
 - `MADiSON_Cheats.dll` – the core runtime library.
 - `bindings.json` – default hotkey configuration.
 - `settings.json` – feature toggles and default values.
 - `README.md` – this documentation.
3. **Locate your game directory.** The typical paths are:
 - Steam: `C:\Program Files (x86)\Steam\steamapps\common\MADiSON`
 - Epic: `C:\Program Files\Epic Games\MADiSON`
 - GOG: `C:\GOG Games\MADiSON`
4. **Copy the DLL and JSON files** into the game’s `BepInEx/plugins` folder. If the folder does not exist, create it:

   ```text
 <GameRoot>\BepInEx\plugins\
   ```
5. **Launch the game** through its normal launcher. On first start you will see a short console window confirming that “MADiSON‑Cheats loaded successfully.”
6. **Verify functionality** by pressing **F1** – the screen should brighten instantly. If nothing happens, consult the *Troubleshooting* section.

> **Optional – Advanced configuration**
> - To adjust the intensity of the full‑bright mode, edit `settings.json` → `"FullBrightIntensity": 1.0`.
> - For language localisation, replace the `en-US` strings in `settings.json` with the appropriate ISO‑639‑1 code and provide translations.

---

## 📌 Supported Game Versions

| Game Build | Supported? | Remarks |
|------------|------------|---------|
| 1.0.0 (initial release) | ✅ | Baseline functionality; all features available. |
| 1.1.0 (July 2024) | ✅ | Minor internal changes; no compatibility impact. |
| 1.2.0 (December 2024) | ✅ | Added support for the new “Nightmare” DLC content. |
| 1.3.0 (June 2025) | ✅ | Updated collision overlay to include new physics objects. |
| 1.4.0 (Future) | ❓ | Anticipated compatibility; will be verified before release. |

> **Important:** If you are running a version not listed above, the utility may load but some features could be disabled or behave unexpectedly. Always keep a backup of your save files before testing on an unverified build.

---

## 🩺 Troubleshooting & FAQ

### The console window never appears, and nothing works.

1. Confirm that the `BepInEx/plugins` directory exists and that `MADiSON_Cheats.dll` is placed directly inside it (no extra sub‑folders).
2. Verify that you are launching the **x64** executable (`MADiSON.exe`). The utility does not support the 32‑bit build.
3. Check Windows Event Viewer for any “Failed to load DLL” messages; missing Visual C++ Redistributables are a common cause.

### My game crashes immediately after enabling a feature.

- **Step 1:** Launch the game with the `--skip-mods` launch option (if you use Steam, add it in the *Launch Options* field). This disables all mods, allowing you to start the game safely.
- **Step 2:** Open `settings.json` and set `"EnableAllFeatures": false`.
- **Step 3:** Re‑enable features one by one, restarting the game each time, to isolate the problematic toggle.

### The hotkeys are not responding.

- Ensure no other program (e.g., Discord overlay, screen recording software) is intercepting the same keys.
- Use the *Reload Config* hotkey (**Ctrl + Shift + R**) after editing `bindings.json`.
- Verify that the `bindings.json` file is valid JSON (you can test it with an online validator).

### I want to add my own custom feature.

The project is open‑source and built on the **BepInEx** framework. To extend functionality:

1. Clone the repository and open `MADiSON_Cheats.sln` in Visual Studio 2022 or later.
2. Add a new class inheriting from `BasePlugin` and implement the desired logic in the `Update` method.
3. Register a new hotkey in `bindings.json` and bind it to your method via the `InputManager`.
4. Build the solution, replace the DLL in the `plugins` folder, and test.

Please submit a pull request if you believe your addition would benefit the community.

---
