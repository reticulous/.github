# Welcome to Reticulous!

**Reticulous** implements the reticulum mesh networking stack for ESP32 embedded systems/boards. It comes with a rich set of tools to do LXMF messaging and Nomad micron mesh browsing and implements some things (such as rnsh remote management) not normally found on reticulum nodes on embedded systems.

Reticulous is built on top of the brand new [**Spangap**](https://github.com/spangap) *Device Application Framework*. In fact, it was developed in parallel with it, yielding both a highly capable reticulum node and a demonstration of what Spangap can do. (In a nutshell, Spangap provides layers on top of the ESP32's RTOS/ESP-IDF that cover everything from facilities for more powerful multitasking, via a modern web-interface, a powerful CLI, SSH, all the way to making mobile-phone-style apps for small LCD screens, so makers of embedded firmware can start with a rich environment all ready to go.)

Back to Reticulous, which comes with ready-made hardware support modules (Spangap calls them 'straddles') for the boards listed under *Board support* below, from the **LilyGO T-Deck Plus** and the **Heltec V4** to the **Seeed Wio Tracker L2 Pro**. Without any special hardware support, the generic version will have no mesh radio, but will still do reticulum mesh over WiFi and let you use the system via a browser or the command line interface, accessible via serial and SSH. It should run on any ESP32-S3 hardware provided it has some amount of PSRAM and flash - 4MB or more of PSRAM and 8MB or more of flash would be ideal.

## Project Overview

Everything is packaged as *straddles* — Spangap's self-contained modules, each bundling an ESP-IDF firmware component and (where relevant) a browser app. A Reticulous build layers the mesh stack and its apps on top of the Spangap platform straddles, which provide the runtime, networking, web UI and LCD shell.

**The Spangap platform (see the [Spangap overview](https://github.com/spangap) for detail):**

- **`spangap`** — the build system and CLI: resolves dependencies, builds inside Docker, generates the boot glue, flashes and monitors.
- **`spangap-core`** — the base runtime: **`init`** (boot dispatcher), **`storage`** (device↔browser value store), **`its`** (the poll-free inter-task IPC everything rides on), **`fs`** (flash/SD filesystem), **`cli`**, **`auth`**, **`cron`**, **`logging`**, **`power-management`** and **`memory`**.
- **`spangap-net`** — WiFi/IP: **`net`**, **`tls`**, **`ntp`**, **`mdns`**, plus optional remote-access services (**`acme`** certs, **`duckdns`**, **`upnp`**, **`wg`** WireGuard, **`sshd`**).
- **`spangap-web`** — the **`web`** HTTPS/WebDAV server, **`webrtc`** DataChannel plumbing and the browser-shell SPA that folds every straddle's UI into one web app.
- **`spangap-lcd`** — the phone-style LVGL UI (launcher, Settings/Log/CLI apps, VT100 terminal) that Reticulous draws its screens on.

**The Reticulous straddles:**

- **`reticulous`** — the buildable itself. It carries no firmware or board code, but ships the browser SPA, the LittleFS data image and the LCD icons, and pulls in the whole family below plus the Spangap platform. You build it *with* a board.
- **`rns`** — the Reticulum stack, centered on the `rnsd` task that owns the entire protocol engine: identity, destinations, the path table, the `Transport` state machine, `Link`s, `Resource`s and reliable in-order `Channel`s. It has no radio or IP of its own — interfaces plug in over `its`, and apps reach it through a byte-array C API.
- **`iface-tcp`** — Reticulum over plain TCP/IP (outbound peers plus an inbound server), HDLC-framed to interop with desktop Reticulum.
- **`iface-lora`** — Reticulum over LoRa radios via RadioLib (SX126x / SX127x / SX128x / LR11x0 / LR2021), up to four on one SPI bus.
- **`iface-espnow`** — Reticulum over Espressif ESP-NOW using the long-range PHY, one RNS packet per frame.
- **`iface-auto`** — zero-config AutoInterface over the local WiFi LAN, wire-compatible with upstream Reticulum's `AutoInterface`.
- **`lxmf`** — the LXMF messaging mailbox: sends/receives signed messages, holds up to ten identities, pays/enforces PoW stamps, and interoperates wire-for-wire with Sideband, NomadNet and MeshChat.
- **`nomad`** — a Nomad Network "text web" client for browsing Micron pages and files hosted on `nomadnetwork.node` destinations over Reticulum Links.
- **`rnsh`** — a Reticulum remote shell (server *and* client) that bridges an already-encrypted mesh Channel into the device `cli` — the mesh-native analogue of SSH.
- **`maps`** — an offline slippy-map viewer on the LCD, blitting pre-baked, GPS-centered map tiles from SD (not RNS-specific; it ships here as a feature straddle).

**Board support** (the `--with` target, provided as Spangap-org straddles):

- **`spangap/hw-lilygo-tdeck`** — LilyGO T-Deck Plus: LoRa (SX1262), 320×240 LCD, QWERTY keyboard, trackball, GNSS and microSD.
- **`spangap/hw-heltecv4-r2`** — Heltec V4 LoRa board, 2 MB PSRAM version (OLED status display).
- **`spangap/hw-heltecv4-r8`** — Heltec V4 LoRa board, 8 MB PSRAM version (OLED status display).
- **`spangap/hw-meshnology-w12`** — Meshnology W12: LR2021 dual-band LoRa behind a 30 dBm front end, 0.96" OLED, GNSS header.
- **`spangap/hw-wismesh-tap-v2`** — RAK WisMesh TAP V2: handheld LoRa (SX1262) with a 2.8" capacitive touch screen, GNSS and microSD.
- **`spangap/hw-lilygo-tbeam-supreme`** — LilyGo T-Beam S3 Supreme: LoRa (SX1262), AXP2101-gated rails, GNSS, battery-backed RTC, 1.3" OLED, 18650 holder.
- **`spangap/hw-waveshare-28b`** — Waveshare ESP32-S3-Touch-LCD-2.8B: a 2.8" 480×640 RGB touch panel with an IMU, a battery-backed RTC and microSD. No radio beyond the SoC's own WiFi/BLE.
- **`spangap/hw-seeed-l2pro`** — Seeed Wio Tracker L2 Pro: LoRa (SX1262), 3.2" 320×240 touch screen, GNSS, audio codec.
- **`spangap/hw-nibble-zero`** — Retia Nibble Zero: ESP32-S3-Zero + LoRa (SX1262), Flipper Zero add-on (headless).
- **`spangap/hw-newsheen-puck`** — Retia Newsheen puck, the driver board of the Newsheen cat lamp: LoRa (SX1262), eight-LED lamp, user button (headless).
- **`spangap/hw-xiao-esp32s3-sx1262`** — Seeed XIAO ESP32S3 + Wio-SX1262: thumb-sized LoRa (SX1262) kit (headless).
- **`spangap/hw-lilygo-t3s3-sx1262`** — LilyGo T3-S3 (LoRa32): SX1262 + microSD (headless).
- **`spangap/hw-lilygo-t3s3-lr1121`** — LilyGo T3-S3 (LoRa32): dual-band LR1121 + microSD (headless).

## Getting started

### Flashing

It is really early days. Some stuff doesn't work yet, some stuff looks ugly. You're literally one of the very first users. If you just want to flash a unit:

**From a browser** — open **[reticulous.net/flashmon](https://reticulous.net/flashmon)** in a Chromium-based browser (desktop Chrome, Edge, Brave or Opera), plug your board in over USB, and click through. It auto-detects which board you have, flashes the matching image (or a generic one), and drops into a serial monitor — no toolchain, no build to pick, and no install.

**From a workspace** — if you have `spangap` installed to build for yourself (below), that same workspace flashes: `spangap flash` after a `spangap build`.

**By hand** — download an image zip from [the catalogue](https://reticulous.net/builds/stable/) and unpack it. Inside is a `reticulous.esptool` argfile naming every binary and the offset it belongs at, so the whole flash is one esptool invocation:

```sh
unzip reticulous_hw-lilygo-tdeck_<stamp>.zip -d image
cd image
esptool.py --port /dev/ttyACM0 write_flash @reticulous.esptool
```

Those three are the whole of it. For watching the serial console there are two: the monitor flashmon keeps open in its browser tab, and `spangap monitor <port>` from a workspace. (The device's CLI is also reachable over the network — the web UI and `ssh` — once it is on one.)

### Building

But much more interesting than just flashing your device is to install `spangap` and compile for yourself.

At this very early stage of their development, both Spangap and Reticulous still lack some of the documentation they will have soon. But to get you started if you can't wait for everything to be finished, here's a very quick description of how to build and flash the software. To do this, you must have `docker` installed and running, and you must have `python`, `git` and `curl`. Nothing will be installed on your system outside of the spangap project directory you initialize. 

The procedure below should work for Linux, Mac and possibly also for Windows Subsystem for Linux (the latter untested as of now). Let's say you are in your homedir on a Mac and want to build the Reticulous mesh networking software that relies on Spangap and run it on the LilyGo T-Deck Plus device connected to port `/dev/cu.usbmodem2101` on your Mac. You'll first need to install `spangap`. For this, you do:

```sh
curl -fsSL https://spangap.org/install.sh | sh
```

Then create the workspace and start a serial monitor: 

```sh
spangap init reticulous && \
cd reticulous && \
spangap monitor /dev/cu.usbmodem2101
```

Leave `spangap monitor` running, it will show you the device log output and once we're done will allow you to switch to CLI mode by simply typing a command.

Now open another terminal window and do:

```sh
cd reticulous && \
spangap build reticulous/reticulous --with spangap/hw-lilygo-tdeck && \
spangap flash
```

*(Replace that `hw-lilygo-tdeck` with `hw-heltecv4-r2` or `hw-heltecv4-r8` to build for the Heltec V4 with 2 or 8 MB of PSRAM, or leave off `--with ...` to get the generic build that works on any ESP32-S3 with at least 4MB of PSRAM and 8MB of flash.)*
