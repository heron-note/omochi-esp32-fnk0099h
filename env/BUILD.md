# Build, flash and update procedures (FNK0099H)

## Build

Environment: ESP-IDF v6.0.3 and a clone of the Muse Gadget SDK
(github.com/facebookincubator/muse-gadget-sdk), working in esp32/.

The board's configuration is the stock S3 DevKitC profile plus two
fragments from this folder:

- sdkconfig.smp-s3 — Bluetooth audio and the MCUmgr SMP service, plus
  the watchdog settings the BLE build validation requires.
- sdkconfig.ota-s3 — the Wi-Fi update acceptance
  (HOMEHUB_OTA_ENABLED and MUSE_GADGET_WIFI_OTA_SAME_BOARD).

Commands (run in the SDK's esp32 folder, ESP-IDF environment loaded):

```
idf.py -B build -DSDKCONFIG=build/sdkconfig -DSDKCONFIG_DEFAULTS="sdkconfig.defaults;devices/sdkconfig.espressif-s3-devkitc-1;sdkconfig.smp-s3;sdkconfig.ota-s3" set-target esp32s3
idf.py -B build -DPROJECT_VER=1.0.1 build
```

Omit -DPROJECT_VER for the base version (the SDK's own version string).
The build does not produce the Bluetooth update envelope; wrap the
signed app afterwards:

```
python3 tools/muse/mcuboot_wrap.py --version 1.0.1 build/muse-gadget.bin build/muse-gadget.mcuboot.bin
```

No SDK token is compiled in. The token is entered by serial console
after flashing (next section).

## First flash (USB, full write)

Write with esptool (chip esp32s3, flash 16 MB, dio, 80 MHz):

- 0x0     bootloader.bin
- 0x10000 partition-table.bin
- 0x17000 ota_data_initial.bin
- 0x19000 phy_init_data.bin
- 0x20000 muse-gadget.bin

On Windows, scripts downloaded from the internet are blocked by the
execution policy until unblocked once (Unblock-File).

Then enter the SDK token by serial console at 115200 baud, one line:

```
>sdk_token=<48-character token>
```

The device answers @sdk_token ok and restarts by itself. After that,
add the gadget in the Muse app (Add Device, press the board's BOOT
button when asked). A token change is one set: serial entry, restart,
pairing redo.

## Bluetooth update (measured 2026-12-06)

Sender: the SDK's bench tool, esp32/tools/mg_ble_client.py, run from a
folder tree that also holds protocols/mgcommands.h at the relative
path the tool expects. On Japanese Windows, set PYTHONUTF8=1 first,
and put the global options (--address, --scan-secs) before the
subcommand. The gadget is not visible to a second sender while it is
connected to the iPhone; turn the phone's Bluetooth off first.

```
python mg_ble_client.py --scan-secs 20 scan
python mg_ble_client.py --address <ADDR> dfu --image muse-gadget.mcuboot.bin --test --reset --unproven
```

When the tool starts retrying, press the board's BOOT button once; the
press admits that one upload. Measured: 1,708,116 bytes in 684 s
(2.4 KB/s), reset and swap 22.8 s, 708 s in total, ending with the new
image active and confirmed. If the new image does not come up healthy,
the bootloader returns to the previous image by itself.

## Wi-Fi update

The build accepts a device.ota call carrying the URL of an image of
this same board, hosted over HTTPS. The 1.0.2 release is the target
prepared for this trial.
