# ESP8266 Pedal HID Dashboard

**Foot-operated multi-mode PC input + CO₂/temperature/humidity & BTC dashboard.**  
Two Arduino-based firmwares work together:

1) **ESP8266 dashboard**
   - Reads **SCD30** (CO₂, temperature, humidity)
   - Renders to a 128×64 **ST7565** using **U8g2**
   - Fetches **Bitcoin** price over HTTPS (CoinGecko) via `WiFiClientSecure` + `ArduinoJson`
   - Rotary encoder selects a mode; sends `MODE:<number>` over UART to the HID controller

2) **Pro Micro pedal HID controller**
   - Pedals:
     - Throttle: **AS5600** (I²C via SoftwareWire on A0/A1)
     - Brake: **MT6701** (I²C on the same bus)
     - Clutch: **A2** (analog)
   - Exposes HID: `Joystick`, `Keyboard`, `Mouse`, media keys
   - Reacts to `MODE:<number>` and switches behaviour (joystick-only, scroll/zoom, media control, desktop switching, video control, …)

> **Use case:** an alternate, hands-free PC input. From sim-racing pedals to media player control or smooth reading/scrolling with free hands.

---

## Folder structure
```
esp8266-pedal-hid-dashboard/
├─ firmware/
│  ├─ esp8266_dashboard/
│  │  └─ esp8266_dashboard.ino
│  └─ pro_micro_pedals/
│     └─ pro_micro_pedals.ino
├─ docs/
│  ├─ wiring-esp8266.md
│  ├─ wiring-pro-micro.md
│  └─ photos/
├─ LICENSE
├─ README.md
├─ .gitignore
└─ secrets.example.h
```
---

## Hardware

- **ESP8266** (e.g., NodeMCU / WeMos D1 mini)
- **Arduino Pro Micro** (ATmega32u4, 5 V logic)
- **Sensors**: SCD30, AS5600, MT6701
- **Display**: ST7565 128×64 (U8g2: `U8G2_ST7565_ZOLEN_128X64_F_4W_SW_SPI`)
- **Rotary encoder**
- **Level shifting**: Pro Micro (5 V) → ESP8266 (3.3 V) UART line uses a resistor divider

**Noise notes:** long leads from pedals to an RJ-45/“ethernet” jack were noisy until shielded. From the jack to the electronics box a shielded factory cable is used; inside the box short internal wires make noise non-critical.

**Temperature caveat (SCD30):** due to self-heating, the measured temperature is typically **about +5 °C** higher than ambient when the sensor is mounted close to warm components and airflow is limited. Consider a compensation offset in firmware and/or better placement/venting.

---

## Pinout

### ESP8266 (from `esp8266_dashboard.ino`)

| Function                 | Pin  |
|--------------------------|------|
| I²C SDA (SCD30)          | D2   |
| I²C SCL (SCD30)          | D1   |
| ST7565 CLK               | D5   |
| ST7565 DATA              | D7   |
| ST7565 CS                | D8   |
| ST7565 DC                | D4   |
| ST7565 RST               | D3   |
| Encoder A (interrupt)    | D6   |
| Encoder B                | D0   |
| UART TX → Pro Micro RX1  | ESP **TX0 / GPIO1** |
| UART GND                 | GND  |

> ESP8266 prints `MODE:<n>\n` on `Serial` (115200). Connect ESP **TX0 (GPIO1)** to Pro Micro **RX1**, and tie grounds together.  
> If you ever drive a **Pro Micro → ESP** signal, level-shift 5 V down to 3.3 V (resistor divider).

### Pro Micro (from `pro_micro_pedals.ino`)

| Function                              | Pin     |
|---------------------------------------|---------|
| SoftwareWire SDA (AS5600 + MT6701)    | A0      |
| SoftwareWire SCL (AS5600 + MT6701)    | A1      |
| Clutch (analog)                        | A2      |
| Buttons (media/other)                 | 2, 3, 4, 5, 6 (INPUT_PULLUP) |
| Serial1 (ESP → Pro Micro)             | RX1 (pin 0) @ 115200 |
| HID                                    | Built-in (32u4): Joystick / Keyboard / Mouse / Media |

I²C addresses: **AS5600** `0x36`, **MT6701** `0x06`.

---

## Modes (high level)

- **Mode 0:** ML - buttons active; pedals idle
- **Mode 1:** GM(Gamer) -  pure HID joystick (throttle/brake/clutch mapped 0..1023)
- **Mode 2:** RD(Reader) scroll/zoom style (pedals → mouse wheel; nonlinear/exponential scaling)
- **Mode 3:** ST(Stopper) - media control shortcuts (e.g., STOP / ESC)
- **Mode 4:** SW(Swicher) - desktop switching (Ctrl + Win + Arrow)
- **Mode 5:** PL(Player) - video player navigation (Space/Arrows, volume, etc.)

ESP8266 selects a mode with the encoder and sends `MODE:x` to the Pro Micro.

---

## Firmware specifics

### ESP8266 dashboard
- **I²C**: `Wire.begin(D2, D1)` for SCD30
- **Display**: `U8G2_ST7565_ZOLEN_128X64_F_4W_SW_SPI` (pins above); fonts/icons configured in code
- **CoinGecko**: `/api/v3/simple/price?ids=bitcoin&vs_currencies=usd`
- **HTTPS**: `WiFiClientSecure` with `setInsecure()`; response parsed with `ArduinoJson`
- **BTC polling**: the chosen interval has been stable in practice for >6 months; **on ESP8266, HTTPS calls can momentarily block and freeze the device for a few seconds** (see Known limitations)

### Pro Micro HID
- **Sensors**
  - **AS5600** raw 12-bit: mask `0x0FFF`
  - **MT6701** raw 14-bit: mask `0x3FFF`
- **Filtering & bounds**: basic clamping/anti-glitch; map to 0..1023
- **Buttons**: short/long press with repeat; media via `HIDRemote` + `Keyboard`/`Mouse`
- **Serial1**: reads `MODE:<n>` lines and switches behaviour accordingly

**Calibration:** there is **no dedicated calibration UI** yet; pedal min/max thresholds are constants in code.

---

## Build & libraries

- Arduino IDE (or PlatformIO, optional)
- **ESP8266**: `ESP8266WiFi`, `WiFiClientSecure`, `ArduinoJson`, `Wire`, `U8g2lib`, `GyverEncoder`
- **Pro Micro**: `Joystick`, `Keyboard`, `Mouse`, `HIDRemote`, `SoftwareWire`

Keep Wi-Fi credentials outside the repo:

```cpp
// secrets.example.h  → copy to secrets.h and fill in
#pragma once
static const char* WIFI_SSID = "YourWiFi";
static const char* WIFI_PASS = "YourPassword";
```
Then in the ESP8266 sketch:
```cpp
#include "secrets.h"  // use WIFI_SSID / WIFI_PASS
```

Add secrets.h to .gitignore.
