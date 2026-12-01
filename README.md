# DD-Feeder-for-LumenPNP-openPNP

DD Feeder Controller / DD 飞达控制器  
64-Channel RS-485 SMT Feeder Controller / 64 路 RS-485 SMT 飞达控制器

## Firmware / 固件

**最新版本见 [Releases → latest](https://github.com/yzwudong/DD-Feeder-for-LumenPNP-openPNP/releases/latest)。**  
**See [Releases → latest](https://github.com/yzwudong/DD-Feeder-for-LumenPNP-openPNP/releases/latest) for the current version.**

| 组件 | 资产 | 用途 |
|---|---|---|
| ESP32-S3 控制器 | `DDFC_<ver>_OTA.bin` | 在线 / 本地 OTA（日常升级） |
| ESP32-S3 页面 | `DDFC_<fsver>_FS.bin` | 页面 OTA |
| ESP32-S3 整片 | `DDFC_<ver>_FULL.bin` | 首次烧录 / 救砖（**会清空 NVS**） |
| 飞达 | `DDF_<fver>_APP.hex` | 485 IAP / STC-ISP（在线升级） |
| 飞达 整片 | `DDF_<fver>_FULL.hex` | STC-ISP 首次烧录 |

控制器与页面要一起升级；只升 OTA 不升 FS，页面仍是旧版。  
Upgrade the controller **and** the FS image together.

## Hardware / 硬件

- ESP32-S3-WROOM-1 N8R2 — 8 MB flash + 2 MB PSRAM
- 4.0" 480×320 ST7796S SPI LCD + XPT2046 resistive touch（LVGL）
- 24 V input; 12 V bus via LMR33630; INA226 power monitor（over-current 4 A default）
- RS-485: UART2, TX GPIO15 / RX GPIO16 / DE GPIO4；上位机 UART1 GPIO17/18
- 8 MB partitions: NVS 0x9000, app0/app1 2 MB, LittleFS 3.9 MB @ 0x410000

> 旧的 ESP32-WROOM-32E（4 MB）固件仅作存档，不再更新。  
> The older ESP32-WROOM-32E (4 MB) firmware is kept for reference only and is no longer updated.

## Changelog / 更新记录

See [CHANGELOG.md](CHANGELOG.md).
