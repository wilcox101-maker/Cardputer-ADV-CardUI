<p align="center"><img src="assets/cover.png" alt="CardUI Launcher for Cardputer ADV" width="100%"></p>

# CardUI Launcher

> CardUI was created by **[INLEI12138](https://github.com/INLEI12138/Cardputer-ADV-CardUI)** as a new front end for **[bmorcelli/Launcher](https://github.com/bmorcelli/Launcher)** (MIT). This repo is a fork of INLEI12138's, with the text translated to English.
> Every function behind the icons — SD install, OTA, WebUI, USB mass storage, partition manager, settings, app registry — is Launcher's original code. CardUI only replaces the boot screen, the main menu and the look of the list menus.

<p align="center">
<img src="assets/screens/boot.png" width="32%"> <img src="assets/screens/home-system.png" width="32%"> <img src="assets/screens/home-apps.png" width="32%">
</p>

---

### Features
- **Boot chooser** — RESUME (run the current app) or LAUNCHER (open the home screen). No countdown: nothing happens until you pick. Goes straight to the home screen when no app is installed. The version is shown in the top-right corner.
- **Phone-style home screen** — 4×2 icons per page. `,` `/` move left/right and turn the page at the edges; `;` `.` move up/down. Page turns, the cursor and opening an app are all animated.
- **Page 1 holds the system functions**, each with its own icon: SD, OTA, WIFI, WEBUI, USB, PARTS, SETTINGS, POWER.
- **APPS pages list the installed apps** with a generic icon: the colour comes from the app name and the tile shows two initials, so no artwork is needed per app. Enter opens Launcher's app menu (launch / rename / backup / delete).
- **Status bar** — four WiFi signal bars while connected, lit by signal strength. No battery readout: this board cannot read its charge state and the voltage-based percentage was misleading.
- **Charge light** — the RGB LED turns green while external power is detected (needs the backlight on; with a wall charger the top switch must be on).
- **WiFi** — always lists the scanned networks before connecting (saved ones are marked `*`); after a failed connection you can fix the password with Change Password.
- List menus use the same navy theme with a blue rounded highlight.

### Keys
| Key | Action |
|---|---|
| `,` `/` | Left / right (turns the page at the edges) |
| `;` `.` | Up / down |
| Enter | Open |
| `` ` `` / Del | Back |

### Flashing
`firmware/CardUI-Launcher-v2.4-cardputer.bin` is a merged full image. It was built before the Launcher 3.1.0 sync; build from source for the newer base. Flash it at **0x0** with a web flasher or M5Burner.
If the screen stays dark, hold G0 while plugging in USB to enter download mode and flash again.

### Building
```bash
git clone https://github.com/wilcox101-maker/Cardputer-ADV-CardUI.git
cd Cardputer-ADV-CardUI
git submodule update --init lib/ArduinoJson lib/Arduino_GFX lib/SensorLib lib/XPowersLib lib/DisplayDrivers lib/ESP32_Button
pio run -e m5stack-cardputer-cardui
```
All CardUI code sits behind `#ifdef CARDUI`; building the stock `m5stack-cardputer` environment still gives you the original Launcher.

### Changed files
| File | What |
|---|---|
| `src/cardui.h` `src/cardui.cpp` | Boot chooser, home screen, animation, input, WiFi list (new) |
| `src/cardui_draw.inc` | All drawing: icons, tiles, status bar (new) |
| `src/cardui_fb.h` | 240×135 framebuffer pushed to the panel in one bulk transfer (new) |
| `src/main.cpp` | Boot flow and main loop hand over to CardUI |
| `src/display.cpp` | New look for list menus |
| `src/onlineLauncher.cpp` | Change Password after a failed WiFi connection |
| `src/settings.cpp` | Keeps the CardUI palette after config reloads |
| `boards/m5stack-cardputer/platformio.ini` | New `m5stack-cardputer-cardui` environment |
| `tools/cardui-preview/` | Desktop preview renderer using the same drawing code |

### Credits & license
CardUI by [INLEI12138/Cardputer-ADV-CardUI](https://github.com/INLEI12138/Cardputer-ADV-CardUI), which this repo forks. Built on [bmorcelli/Launcher](https://github.com/bmorcelli/Launcher), MIT License; synced to Launcher 3.1.0 (`20f41f0`) and kept in step by a weekly sync, with each sync logged in [UPSTREAM-SYNC.md](UPSTREAM-SYNC.md). The original copyright notice is kept in [LICENSE](LICENSE). The upstream documentation is in [README-Launcher.md](README-Launcher.md).
