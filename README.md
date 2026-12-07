# ESP32_Store

An on-device **firmware + Lua-tool marketplace** for an ESP32-S3 launcher board.
The device browses a JSON catalogue and installs firmware images or Lua tools
over the network - no cable, no reflash from a PC.

> Personal project. Firmware images are prebuilt for a specific board
> (ESP32-S3, ST7735S 160x128 display, 5-way buttons, WS2812 LED).

## Contents

| Path | What it is |
|------|------------|
| `firmwares/` | Ready-to-flash firmware images |
| `firmware_catalog.json` | Machine-readable index of the firmware images |
| `lua_tools/` | Downloadable Lua scripts that run on-device |
| `lua_tools_catalog.json` | Index of the Lua tools (name, version, description, tags) |

## Firmware catalogue

| Image | Description |
|-------|-------------|
| `Marauder-launcher-s3-v1.17.0.bin` | ESP32 Marauder v1.17.0 built for the launcher S3 board - ST7735S 160x128, 5-way buttons, WS2812. App-only image for `ota_1`. |
| `Bruce-my-esp32s3-st7735.bin` | Bruce firmware for ESP32-S3 with an ST7735 1.8in display (green tab), 16 MB flash + 8 MB PSRAM. |
| `Blink.ino.bin` | Minimal sanity-check build. |

## Lua tools

Scripts installed from the on-device marketplace, running in a sandboxed Lua
runtime with hardware bindings:

- **Weather Station** - live weather from the Open-Meteo API (temperature, humidity, wind)
- **ADC Signal Analyzer** - real-time ADC waveform with min/max/avg
- **ADC Oscilloscope**
- **System Dashboard** - CPU, heap, WiFi, uptime, animated LED
- **WiFi Signal Meter** - signal bars + dBm
- **WiFi Scanner**
- **Network Speed Test** - throughput in KB/s
- **I2C Device Scanner**
- **BLE Scanner**
- **GPIO Monitor**
- **RGB Color Mixer** - 3 ADC pots to a colour preview
- **LED patterns**
- **System Info**

The full list with versions is in [`lua_tools_catalog.json`](lua_tools_catalog.json).
The runtime API (`disp`, `gpio`, `i2c`, `adc`, `pwm`, `uart`, `wifi`, `net`, `fs`,
`led`) is documented in [`lua_tools/README.md`](lua_tools/README.md).

## Install flow (on the device)

1. Open **App_AICode**
2. **Marketplace** - browse tools (name, version, description)
3. Select a tool, press **Install**
4. **Scripts** - the tool appears in the list
5. Select and **Run**

## Hardware

- ESP32-S3, 16 MB flash, 8 MB PSRAM
- ST7735S 160x128 TFT display
- 5-way navigation buttons, WS2812 addressable LED

## Writing your own tool

Drop a `.lua` file in `lua_tools/`, add an entry to `lua_tools_catalog.json`, and
it becomes installable from the marketplace. See `lua_tools/README.md` for the
drawing API and hardware bindings.

## Notes

- Firmware images target specific boards; flashing the wrong image will not boot.
- Personal/hobby project - issues and PRs welcome.

---

Built by [Abhiram](https://github.com/Abhiram9641).
