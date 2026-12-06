# omochi-esp32-fnk0099h

Muse Gadget firmware for the Freenove ESP32-S3 board (FNK0099H,
ESP32-S3-WROOM-1, 16 MB flash, 8 MB PSRAM, no display).

Built from the stock Muse Gadget SDK with two update routes enabled:

- Bluetooth update (MCUmgr SMP) — measured on real hardware 2026-12-06.
- Wi-Fi update (device.ota with a URL, same-board images only) — build
  enabled; the over-the-air trial is the next step.

## Layout

- `env/` — the build environment: the sdkconfig fragments that define
  this board's firmware, and BUILD.md with the full build, flash and
  update procedures.
- `releases/<version>/` — one folder per released build: the app image
  (muse-gadget.bin), its MCUboot envelope for Bluetooth updates
  (muse-gadget.mcuboot.bin), the full-flash components (bootloader,
  partition table, ota data, phy data), and SHA256SUMS.

## Releases

- 1.0.0 — the base build with both update routes enabled.
- 1.0.1 — the current build. Sent to the board over Bluetooth on
  2026-12-06 (transfer 2.4 KB/s, 708 s in total) and confirmed running.

## Notes

- The SDK token is never in this repository. It is entered into the
  device by serial console after flashing and lives in the device's NVS.
- Images are signed with the SDK repository's development key, as in the
  stock builds.
