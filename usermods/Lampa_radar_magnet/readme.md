# Lampa_radar_magnet

Usermod for a school project lamp: ESP32 DevKit V1 + SK6812 RGBW strip (60 LEDs) + RCWL-0516 radar + reed contact with a magnet.

## Behaviour

- **Reed contact (GPIO14 to GND, internal pull-up):** every time the magnet is brought to the contact, the lamp toggles on/off.
- **Radar RCWL-0516 (OUT to GPIO27):** when the lamp is off and the radar detects motion, the lamp turns on. A lamp turned on by the radar turns itself off after `casZhasnutiMin` minutes (default 5) without motion. A lamp turned on by hand (magnet or web UI) is never turned off by the radar.

- **Boost effect:** a new effect "Boost" in the effect list lights every other LED with the first segment colour (set white and 100 % brightness). With 60 LEDs only 30 are lit, about 1.8 A at full white.

All values can be changed in WLED under *Config → Usermods → LampaRadarMagnet* (`pinRadar`, `pinMagnet`, `radarZapina`, `casZhasnutiMin`).

## Wiring

| Part | Pin |
|---|---|
| LED strip DIN (through 330 Ω) | GPIO13 |
| Radar OUT | GPIO27 |
| Reed contact | GPIO14 + GND |

The LED strip is powered from the 5 V branch, never through the ESP32 board.

## Build

Create `platformio_override.ini` in the repository root (it is gitignored):

```ini
[platformio]
default_envs = lampa_esp32

[env:lampa_esp32]
extends = env:esp32dev
custom_usermods = Lampa_radar_magnet
build_flags = ${env:esp32dev.build_flags}
  -D WLED_RELEASE_NAME=\"Lampa_ESP32\"
  -D SERVERNAME=\"Lampa\"
  -D DATA_PINS=13
  -D LED_TYPES=TYPE_SK6812_RGBW
  -D PIXEL_COUNTS=60
  -D DEFAULT_LED_COLOR_ORDER=COL_ORDER_GRB
  -D ABL_MILLIAMPS_DEFAULT=1800
  -D LED_MILLIAMPS_DEFAULT=60
```

Then run `npm ci && npm run build` and `pio run -e lampa_esp32 -t upload`.

`ABL_MILLIAMPS_DEFAULT=1800` keeps the whole lamp under a 5 V / 2 A charger: WLED lowers the brightness automatically so the estimated current stays below 1.8 A. 60 LEDs at full white would need about 3.6 A, so with this charger full white runs at roughly half brightness.
