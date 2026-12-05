# Changelog

## 26120506 — 2026-12-05

### ESP32 controller

- Bug fix.

## 26120419 — 2026-12-04

### ESP32 controller

- Bug fix.

## 26120315 — 2026-12-03

### ESP32 controller

- Bug fix.

## 26120251 — 2026-12-02

### ESP32 controller

- Bug fix.

## 26113026 — 2026-11-30

### ⚠️ Hardware platform change (breaking)

- This release targets **ESP32-S3-WROOM-1 N8R2** (8 MB flash + 2 MB PSRAM) only.
- The ESP32-WROOM-32E (4 MB) build is retired. The pin map and the 8 MB partition table differ,
  and online OTA does not check the chip model — **do not let 32E boards upgrade to these assets**.
- First S3 release.

### ESP32 controller

- Single build environment `[env:esp32s3]`; 8 MB layout from `partitions_8mb.csv`
  (NVS 0x9000, otadata 0xE000, two 2 MB app slots, 3.9 MB LittleFS at 0x410000).
- GPIO map rewritten for the S3 module (see `docs/S3迁移方案.md` §3).
- Status LED on GPIO42; function key GPIO2; factory reset GPIO35 (hold 5 s).
- Logs over native USB CDC (GPIO19/20), mirrored to UART0 (GPIO43/44).
- Removed the old serial-TFT backend: `default_ota.csv`, `lib/espSoftwareSerial`,
  `lib/ghostl` and the screen protocol are gone.

### Display (new)

- 4.0" 480×320 ST7796S SPI LCD with XPT2046 resistive touch, driven by LVGL.
- Panel auto-detected at boot via `RDDID` (`00 77 96`); a missing panel boots headless
  (web UI + AP still available) instead of hanging in TFT init / watchdog reset.
- LVGL skeleton: top bar, 5-tab bar, status page (online / issues / production / power / feed /
  uptime), language toggle and toasts; the other four tabs are placeholders in this build.
- Screen brightness / sleep / language / theme live in NVS `ui/*`; editable on the screen and
  (super admin) from the web. Screen and web language/theme stay independent.

### Power and protection

- Bus power switch is now active-LOW (AO3400 N-MOS on GPIO40).
- Over-current protection moved from SGM2593 `nFAULT` to INA226 polling: 4.0 A default,
  200 ms debounce, adjustable from the web (super admin);
  `GET /api/power` reports `oc_mA` / `oc_ok`.
- Calibration-connector detect on GPIO8: calibration refuses to start when the connector is not
  seated and aborts when it is unplugged.
- Calibration limits on GPIO36 (0°) / GPIO37 (90°).

### Web

- New `panel.html` (screen diagnostics + service operations) and `settings.html`.
- New endpoints: `GET /api/panel`, `POST /api/panel/settings`, `POST /api/power/oc`.
- Server-side language packs `data/lang/zh.txt` / `en.txt`.
- Web permission matrix refreshed (`docs/Web权限矩阵.md`).

### Feeder

- Unchanged: 26111603 (`DDF_26111603_APP.hex`), re-uploaded as required by the release rules.
  - power-on servo stagger by address / ChipID;
  - RETRACT then PWM off.

## 26111606 — 2026-11-16

### ESP32 controller

- Fixed OTA version comparison between 8-digit release asset versions (26111606) and 10-digit firmware versions (2026111606).
- Online OTA now correctly detects a newer release.
- Release repository remains yzwudong/DD-Feeder-for-LumenPNP-openPNP.

## 26111605 — 2026-11-16

### ESP32 controller

- GitHub OTA repository changed to `yzwudong/DD-Feeder-for-LumenPNP-openPNP`.
- Release asset names unchanged:
  - `DDFC_*_OTA.bin`
  - `DDFC_*_FS.bin`
  - `DDF_*_APP.hex`
- Online OTA now reads GitHub Releases (`/releases/latest`).
- `FW_GITHUB_OWNER` / `FW_GITHUB_REPO` updated.

### Feeder

- Same feeder firmware as 26111603:
  - power-on servo stagger by address / ChipID;
  - RETRACT then PWM off.

## 26111603 — 2026-11-16

### ESP32 controller

- Calibration limit inputs moved to GPIO32 (0°) / GPIO33 (90°).
- GPIO14 reserved as service key:
  - short press: 485 bus power ON/OFF
  - double press: rescan feeders
  - long press: no action
- Factory reset remains GPIO34, hold 5 s.
- `app.js` v62.
- 485 power nFAULT / auto-reset / LOCK / RECOVER messages added to UART0.
- Normal Web M600 pacing: minimum 700 ms after the previous M600 reply.
- Event log ring increased from 16 to 32 entries.
- OTA/FS update fix: `ensureUnlock()` re-checks `/api/unlock/status` instead of trusting stale page state.

### Feeder

- Servo power-on initialization staggered by RS-485 address:
  - delay = address × 50 ms; address 63 starts about 3.15 s later.
- Unconfigured address 99 uses `ChipID[2] & 0x3F` for the same stagger.
- Servo is driven to RETRACT, then PWM is switched off after `time_to_settle`.
- Reduces the 64-feeder simultaneous 5 V inrush.
- Removed unused `UART_Write`, `UART_WriteString`, `HEX_TABLE`, `SYS_SetClock`, `SYS_TrimClock`.
- App ROM: 20,836 / 20,992 bytes (156 B free).

## 26111602 — 2026-11-16

### Feeder

- First version of power-on servo stagger by RS-485 address.
- RETRACT settle then PWM off.

## 26111601 — 2026-11-16

### ESP32 controller

- UART0 diagnostics for 485 bus power:
  - `[PWR] nFAULT low -> auto-reset`
  - `[PWR] nFAULT low -> BUS POWER OFF`
  - `[PWR] nFAULT recovered`
  - `[PWR] repeat fault in watch window -> LOCK OFF`

## 26111510 — 2026-11-15

### ESP32 controller

- Event log ring increased from 16 to 32 entries.
- Web/app strings updated to "latest 32".

## 26111508 / 26111507 / 26111505 / 26111503 — 2026-11-15

### ESP32 controller

- Web automatic feed:
  - sent count N/X;
  - stop button;
  - `/api/feed/stop` clears queued M600;
  - production lock cancels pending automatic feed.
- Lightweight `/api/feed/status` polling.
- Fixed FS upload `locked` after OTA reboot by re-querying unlock state.
- Added missing Chinese `feeder.feedSent` / `feedStop` strings.
- Material feed stop/progress and production-lock integration.

## 26111501 — 2026-11-15

### ESP32 controller

- 485 bus power switch moved from GPIO5 to GPIO21 (non-strapping).
- Buzzer remains GPIO25.
- nFAULT remains GPIO13; external 10 kΩ pull-up recommended, internal pull-up as fallback.

## 26110800 — 2026-11-08

### ESP32 controller

- Production lock idle release 10 s → 30 s.
- Overview and feeder detail show production-lock text in Chinese/English.
- Event log `ev.timeHint` English fix; immediate re-render on language change.
- Feeder detail M600 reply wait 3 s → 6 s.

## 26110701 / 26110700 — 2026-11-07

### ESP32 controller

- Production queue and production lock:
  - UART1 M600/M601 highest priority;
  - UART1 M610 S1 priority but does not start lock;
  - first UART1 M600 starts lock;
  - manual release until next UART1 M600;
  - Web M600/M601/M602/M603/M610 and scan rejected during lock;
  - heartbeat only when queues idle;
  - normal command TTL 5 s;
  - M602 de-duplication;
  - M600 10 s / M601 5 s timeouts.

## 26110501 — 2026-11-05

### ESP32 controller

- Feeder detail N20 timeout default 800 → 1000 ms.

## 26110401 — 2026-11-04

### Feeder

- N20 X0/X1 semantics:
  - X0: feedback required; timeout = E1 error.
  - X1: feedback optional; timeout = ok, no error.
- N20 timeout default 1000 ms.
- Final F4/F8/F16/F24 segment stops at FULL.
- M601 performs post-pick retract from FULL.

## 26110400 — 2026-11-04

### ESP32 controller

- Web feed distance selection no longer reset to 4 mm by auto refresh.
