# HC33 port: Heltec HT-HC33 + ESPHome + HaLow + OpenMANET

Handoff from a claude.ai chat. Read this, then read the repo's own `CLAUDE.md`,
`PATCHES.md`, `docs/ESPHOME_COMPAT.md` and `docs/HARDWARE.md` before editing anything.

## Goal

1. Get the Heltec HT-HC33 (ESP32-S3 + OV3660 camera + MM6108 HaLow) working in ESPHome.
2. Make the HaLow radio work through this fork's `halow:` component.
3. Eventually have it talk to an OpenMANET network (see "OpenMANET context").

Priority order: camera on 2.4 GHz Wi-Fi first, HaLow second. HaLow is the
experimental part and must not block the camera.

## Immediate blocker: SDK compile error

Building a config with `halow:` fails in Morse's SDK shim, not in this repo's code:

```
mm-iot-esp32/framework/mm_shims/crypto_mbedtls_mm.c
  :1125  error: implicit declaration of function 'mbedtls_pk_ec'
  :1125  error: passing argument 2 of 'mbedtls_ecp_gen_key' makes pointer from integer
  :1154  error: initialization of 'mbedtls_ecp_keypair *' from 'int'
  :1651  error: implicit declaration of function 'mbedtls_ecp_muladd'
```

What has been tried (all produced the same error):
- Original `sweitzja/esphome-halow`, ESP-IDF 5.5.6 (ESPHome default at the time).
- Same, with `framework: version: 5.5.2` pinned. Headers in use were 5.5.2's, still failing.
  So the IDF patch version is not the cause.
- `DefeatedWarrior/esphome-halow` fork (pins SDK commit `96d9bf4`, morselib 2.10.4).
  Same first error. Unclear whether the old SDK checkout at
  `/root/.esphome/mm-iot-esp32` was deleted before this build, and whether a leftover
  `version: 5.5.2` pin was still in the YAML (the toolchain folder `esp-14.2.0_20251107`
  suggests it was).

Working hypothesis (unconfirmed): the sdkconfig that ESPHome generates leaves out mbedTLS
elliptic-curve features that the shim calls, so the headers do not declare
`mbedtls_pk_ec` / `mbedtls_ecp_muladd`. The fork was only verified on ESPHome 2026.9.1.

Next steps, in order:
1. Confirm the SDK checkout is at `96d9bf4`:
   `cd /root/.esphome/mm-iot-esp32 && git log -1 --format=%h`. Delete the folder and rebuild
   if not.
2. Make sure there is no `version:` pin under `esp32: framework:`.
3. Find the generated sdkconfig for this build and inspect the mbedTLS options:
   `grep -E "MBEDTLS_(ECP|ECDH|PK_|DEPRECATED)" <sdkconfig>`.
   Also check the headers: `grep -n "mbedtls_pk_ec\|muladd"` in the IDF framework's
   `components/mbedtls/mbedtls/include/mbedtls/{pk,ecp}.h`, and note whether they sit
   inside an `#if`.
4. Depending on what that shows: either add `sdkconfig_options` to enable the missing
   mbedTLS features, or patch the shim (this fork already patches SDK files, see
   `PATCHES.md`, so follow its existing mechanism). Do not hand-edit files under
   `~/.esphome` as a permanent fix since the SDK gets re-downloaded.
5. Record the ESPHome version used (builder footer) in `PATCHES.md`. If the root cause is a
   newer-ESPHome break, consider an upstream issue/PR.

Unknown: the ESPHome version in the builder. Ask the user if you need it.

## Hardware: Heltec HT-HC33 (silkscreen "HT-HC33 V1.0")

- ESP32-S3R8 (8 MB octal PSRAM), 16 MB flash, micro-SD, USB-C, USER and RST buttons.
- HaLow module HT-HC01 (MM6108). One U.FL connector next to it.
- OV3660 camera on a 24-pin 0.5 mm FFC with a latch (close the latch after inserting).
- Bought on Amazon, $34.90. Check the module is the 915 MHz (US) variant.
- Antenna: attach the HaLow antenna before any HaLow firmware runs.
- V2 of the board exists (higher TX power, extra 2.4 GHz U.FL). The user has V1.0, so
  V2 docs may not apply.

> **Correction (2026-12-14):** Heltec's text source,
> `HelTecAutomation/ESP_HaLow` -> `variants/HT-HC33/pins_arduino.h`, matches every
> camera and HaLow pin below except two: the camera has **PWDN on GPIO20 and no reset
> pin** (`RESET_GPIO_NUM -1`). The diagram's "ResetB 41" and "no PWDN" were wrong or
> misread. The camera build gets `power_down_pin: GPIO20`. That file is for the current
> board; the user has V1.0, so V1.0-specific differences remain unchecked.
>
> **Verified:** with `power_down_pin: GPIO20` and no reset pin, the camera initialises on
> ESPHome 2026.11.3 (previously `ESP_ERR_NOT_SUPPORTED`, which the driver also returns when
> no sensor answers on I2C) and streams about 2 fps at 640x480 over Wi-Fi.
>
> **Serial logging:** ESPHome's default logger for this board is `USB_SERIAL_JTAG`.
> Setting `hardware_uart: UART0` did not make app logs appear on the CP210x COM port
> (only the ROM boot banner does), cause not yet found. Use the network log.

### Pin map (transcribed from Heltec's "HT-HC33 Pin Layout" diagram, J1 left, J2 right)

Camera (parallel DVP):

| Signal | GPIO | Signal | GPIO |
|---|---|---|---|
| XCLK | 47 | Y2 (D0) | 17 |
| PCLK | 21 | Y3 (D1) | 13 |
| VSYNC | 40 | Y4 (D2) | 12 |
| HREF | 39 | Y5 (D3) | 14 |
| SIO_D (SDA) | 45 | Y6 (D4) | 18 |
| SIO_C (SCL) | 42 | Y7 (D5) | 46 |
| ResetB | 41 | Y8 (D6) | 48 |
| (no PWDN pin shown) | | Y9 (D7) | 38 |

HaLow module (SPI to MM6108), the values for the `halow:` pin options:

| Option | GPIO | Diagram label |
|---|---|---|
| cs_pin | 2 | SPI_CS |
| mosi_pin | 3 | SPI_MOSI |
| clk_pin | 4 | SPI_CLK |
| miso_pin | 5 | SPI_MISO |
| irq_pin | 6 | SPI_INT |
| busy_pin | 7 | MM_BUSY |
| reset_pin | 8 | MM_RST |
| wake_pin | 9 | MM_WAKE |

SD card: GPIO10 (CS), 11 (MOSI), 15 (CLK), 16 (MISO). No conflicts with camera or HaLow.
Other: USER button GPIO0, ADC_IN GPIO1, GPIO43/44 are U1CTS/U1RTS on the header.
Strapping note: GPIO45 and GPIO46 are ESP32-S3 strapping pins but are used for SDA and a
camera data line per Heltec's own wiring. If boot is flaky with the camera attached,
look here first.

The pin map comes from a diagram image. If anything fails mysteriously, re-check pins
against the original at https://heltec.org/project/ht-hc33 before suspecting anything else.
Heltec's Arduino examples (`halowCameraWebServer`) should contain a text version of the
camera pins to cross-check.

## What is and isn't known

Known / likely:
- The camera and I2C config in `hc33-cam.yaml` follows ESPHome's `esp32_camera` docs
  (needs `i2c_id`, PSRAM). ESPHome supports the OV3660.
- The fork's `halow:` component is station-mode only, MM6108 only, and defaults to the
  Quectel/Seeed BCF `bcf_mf16858.mbin`.

Unverified, do not assume:
- **BCF file:** the default BCF is for a different module. The correct one for the
  HT-HC01 should come from Heltec's HaLow framework or Morse's firmware repo. A wrong BCF
  can mean wrong RF calibration/power. Find the right one before transmitting for long.
  **Lead (from a web read of Heltec's repo; the files themselves not checked):**
  `HelTecAutomation/ESP_HaLow/boards.txt` sets `HT-HC33.build.bcf_lib=bcf_mf08551` and
  `HT-HC33-V2.build.bcf_lib=bcf_HC01_V2_L`. The pinned SDK (`96d9bf4`) ships no
  `bcf_mf08551` (it has `mf28551`, `mf08651_us/jp`, `mf16858`, and others). Heltec
  also uses morselib 1.15.x, so a Heltec BCF may not match this SDK's firmware 1.17.6 (the
  firmware and BCF must come from the same SDK version, see CLAUDE.md). Which entry matches
  the user's "HT-HC33 V1.0" silkscreen is not confirmed.
- That the HC33 works with this component at all (author tested only XIAO ESP32-S3 +
  Seeed Wio-WM6180, and has not re-tested the fork on hardware).
- That the HaLow radio can join OpenMANET (see below).
- Heltec says video is limited on this board, so expect stills/low-rate MJPEG. Peak
  TCP is about 6.5 Mbps per Heltec.
- Power save is disabled by the component (MM6108 BUSY pin firmware bug).

## OpenMANET context

- OpenMANET nodes: HT-HD01 V2 running OpenMANET 1.8.1 (OpenWrt 24.10, kernel 6.6.138,
  hostname `ht-hd01-v2-df5f`), plus a Pi 3B + WM1302 HAT + Wio-WM6108 node.
- OpenMANET's HaLow side is an 802.11s mesh. This component is a plain HaLow **station**
  and does not speak 802.11s. Joining requires some node to expose a normal HaLow AP.
  Open question: does any OpenMANET node (or a separate HaLow AP) do that?
- OpenMANET gives each mesh point its own DHCP scope and a 2.4/5 GHz SSID, so the HC33 can
  join on 2.4 GHz and ESPHome works that way today (this is the fallback path).
- The Mesh Gate NATs the mesh upstream, so Home Assistant cannot connect inward to the
  ESPHome native API across it. Use MQTT, or put HA on the mesh, or route properly. The
  fork's README documents the same NAT/bridging problem (it disables masquerade on a
  HaLowLink 2).

## Test plan

1. `hc33-cam.yaml` with the camera blocks commented out: confirm it joins the OpenMANET
   2.4 GHz SSID. (No pin numbers needed.)
2. Enable i2c + camera. With `scan: true` the log should show the OV3660 at 0x3C.
3. Then `hc33-halow-test.yaml` (no camera): confirm the build, the boot, MM6108 firmware
   load, then press the scan button and see whether any HaLow AP is found.
4. Only then think about OpenMANET compatibility and combining camera + HaLow.

## Conventions

- Keep camera work and HaLow work in separate YAMLs until both are proven.
- Never invent GPIO numbers or BCF filenames. Say when something is a guess.
- Secrets used by the example YAMLs: `wifi_ssid`, `wifi_password`, `halow_ssid`,
  `halow_password`.
- The user runs ESPHome in the Home Assistant builder (container paths like `/data/cache`
  and `/root/.esphome`). Commands for diagnosing builds should be runnable there.