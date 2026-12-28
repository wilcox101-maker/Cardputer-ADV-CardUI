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

## 2026-12-28: 20f41f0 → ac2d3fc, automatic, non-UI only
Upstream commits:
- `ac2d3fc` Merge PRs #528, #533 and #534
- `d251c05` SD workarounds
- `9ab20c0` SD: wait for a card that was saving when the chip restarted
- `1f55815` SD: join a card that is already running, and leave it running
- `c703ba1` display: let one-button boards select in lists again
- `4c054c1` m5stack gesture on slider
- `496de48` ui Fixes and extend partition tablem position
- `4b459dd` Add M5Stack ToughC5 support
- `5e7cfb7` SD: wait for a card that was saving when the chip restarted
- `e75ece8` SD: join a card that is already running, and leave it running
- `33e222a` display: let one-button boards select in lists again
- `d08b8a3` touch fix for 8018S043C
- `166faf3` fix?
- `7902dfe` Add M5Stack ToughC5 support
- `2a54268` readme
- `70a5f98` Ui Improvements
- `ec06728` Merge branch 'pr-507'
- `500a1fe` Merge pull request #506 from valleytechsolutions/m5stack-corep4x
- `2752298` Publish list
- `86c43a9` Merge branch 'main' into espressif-esp-mosaico-v12
- `10bcca7` Chain captain
- `96b9244` Merge pull request #518 from stelios333/main
- `28186a5` Round Display enhancements
- `264d18b` SeeedStudio SenseCAP Watcher W1-A
- `47aa40d` Fix ESP-Mosaico power, touch, display and USB navigation
- `67ad245` Merge upstream main into the ESP-Mosaico port
- `51cd8d9` SeeedStudio MeshPager X2
- `3b08222` Merge branch 'bmorcelli:main' into main
- `fe67316` Warn before overwriting APP partition backups
- `6760c7d` Add StopWatch
- `518e96c` Merge pull request #508 from dcarnicer/waveshare-esp32-s3-epaper-397
- `ebbbff4` Merge pull request #509 from dcarnicer/usb-msc-s3-console
- `dcbe403` Merge pull request #513 from zeiphon/defer-sd-init-until-launcher
- `7fb24e5` Merge pull request #514 from stelios333/main
- `96be25a` Merge pull request #512 from pavelmachek/m_1_powersaving
- `1166c55` Merge pull request #503 from valleytechsolutions/waveshare-esp32-s31-touch-lcd-43c
- `a3ccde5` Bump DisplayDrivers to the merged SSD1677 fast clean
- `7c61399` option to backup app partitions
- `a2be15a` Defer SD card init until the user enters the Launcher
- `0c857d4` t-deck-max: turn off GPS, we don't need it so save power
- `2bb2d27` t-deck-max: don't turn on modem/backlight on boot
- `283fc00` USB MSC: keep the stick icon inside portrait screens
- `e85e694` USB MSC: give the PHY back to the console on ESP32-S3
- `c87af50` Bump DisplayDrivers for the SSD1677 fast clean
- `32ea67e` Add Waveshare ESP32-S3-ePaper-3.97
- `290d0ea` input: read held keys under the input lock
- `a4ba978` main: clear LongPress before opening the boot app picker
- `79e88b3` keyboard: one step per long press on 3-button e-paper boards
- `14b27af` display: fix hold Prev to leave a list
- `353c4dd` main: don't flush the main menu twice
- `88a92fe` display: add E_PAPER_NO_TEXT_SCROLL
- `590266d` Build the CoreP4X target in CI
- `3dc76b3` Build ESP-Mosaico v1.2 in CI and keep the hardware checklist current
- `352b772` Initialize the P4 SDIO clock before probing the optional C6
- `6a0bd7d` Support M5Stack CoreP4X with Ethernet and optional A172 Wi-Fi
- `94d26ef` Debounce Mosaico touch and prevent repeated panel initialization
- `d9af1dd` Add ESP-Mosaico v1.2 Launcher target
- `0703c6c` Add Waveshare ESP32-S31-Touch-LCD-4.3C support

Held UI-path changes (not applied, review by hand):
- `src/display.cpp`
- `src/display.h`
- `src/main.cpp`
- `webUi/scripts.js`
