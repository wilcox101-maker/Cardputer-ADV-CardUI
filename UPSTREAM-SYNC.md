# Upstream sync log

This fork follows [bmorcelli/Launcher](https://github.com/bmorcelli/Launcher) for **non-UI** changes: drivers, boards, OTA and install, SD, partitions, WiFi, the build and libraries. UI files belong to CardUI, so upstream changes to them are held for review and not applied automatically.

**UI paths (held for review):** `src/display.*`, `src/main.cpp`, `src/cardui*`, `webUi/`, `assets/`, `support_files/BootImagePNGMaker.py`, `support_files/*.TTF`.

The last applied upstream commit is recorded in `.upstream-sync`. The `Sync upstream Launcher` workflow runs every Monday at 09:00 UTC, or on demand. It applies non-UI changes, opens a PR, and adds an entry below.

## 2026-12-12: acf8920 → 20f41f0 (3.1.0), applied by hand, all files
Non-UI changes taken:
- **Cardputer ADV:** keypad events recovered after missed TCA8418 interrupts (#498, `c3e6b2d`).
- **Cardputer:** release partition table (`custom_8Mb.csv`), and `CORE_DEBUG_LEVEL=4` removed.
- **Toolchain:** Arduino core v4, pioarduino 61.04.00, new core libraries tarball; `wifi_crypto` adjusted for it.
- **OTA and install:** the update system was hardened (#492), partitions reordered, Tab5 OTA install fixed, ESP32-S31 bootloader address fixed in `merge.py`.
- **SD:** `sd_diskio.cpp` vendored with transport-layer protection, and cards that answer CMD8/CMD59 without the idle bit are now accepted.
- **Boards:** AtomS3R (with auto-detect), Korvo-1, lcdwiki ES3C35P, Waveshare C3 LCD 1.47, C6 Touch LCD 2.8 and S3 AMOLED 2.16; Wio Tracker L2 power fixes.
- **Libraries:** Arduino_GFX now comes from bmorcelli's fork (branch `korvo-1`); DisplayDrivers, SensorLib and the new ESP32_Button submodule were bumped.

UI-path changes in this range: `support_files/BootImagePNGMaker.py` and `OCRAEXT.TTF` (upstream boot-image generator, not used by CardUI). Applied as-is.
