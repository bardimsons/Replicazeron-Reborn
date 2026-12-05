# REPLICAZERON REBORN — STM32F103 Blue Pill Firmware & WebHID

> **WARNING — STM32F103C8T6 (BLUE PILL) HARDWARE ONLY**
>
> The firmware (`.bin`) and wiring configuration in this repository are **designed and compiled exclusively for the STM32F103C8T6 (Blue Pill) microcontroller board**. **Do not** flash this binary to any other MCU (RP2040, Pro Micro/ATmega32U4, STM32F4, Black Pill, etc.).

**STM32Cube HAL + TinyUSB (`stm32_fsdev`)** firmware and **WebHID Configurator** for the 24-key + 5-way tactile switch + analog thumbstick ergonomic gaming keypad built on the **STM32F103C8T6 Blue Pill**.

### **WebHID URL:** https://bardimsons.github.io/Replicazeron-Reborn/

---

## 1. Hardware Wiring Guide (Based on `9R/replicazeron_schematics`)

This build follows the original [9R/replicazeron_schematics](https://github.com/9R/replicazeron_schematics) **5 Columns × 6 Rows (`COL2ROW`)** switch matrix using **30× `1N4148` diodes**.

### A. Diode Polarity (`COL2ROW`)

The firmware drives each **Row `LOW`** sequentially and reads all **Columns (`INPUT_PULLUP`)**. Solder every `1N4148` diode in the exact orientation below:

```text
Column Pin (col_0..col_4) ──▶ [ Switch ] ──▶ Anode (+) ──|▶|── Cathode (Black Band) ──▶ Row Pin (row_0..row_5)
```

> **Important:** The black band (**Cathode**) of each `1N4148` diode must always point toward the **Row** line (`row_0..row_5`).

### B. STM32F103C8T6 Blue Pill Pin Mapping

| Schematic Signal | STM32F103 Pin | Function / Notes |
| :--- | :--- | :--- |
| **`col_0`** | `PA7` | **LittleFinger** tower + `SideButtonLeft` (`K01`–`K06`) |
| **`col_1`** | `PA6` | **RingFinger** tower + `Base Button` (`K07`–`K11`, `K23`) |
| **`col_2`** | `PA5` | **MiddleFinger** tower + `SideButtonRight` (`K12`–`K16`, `K22`) |
| **`col_3`** | `PA4` | **IndexFinger** tower + `SideButtonThumb` (`K17`–`K21`, `K24`) |
| **`col_4`** | `PB4` | **Thumb** module: `5-Way Digital` (`row_0..row_4`) + `AnalogStick_Click` (`row_5`) |
| **`row_0`** | `PA15` | Row 0 of each finger tower + `5-Way UP` (Bootmagic `Esc`: `PA7` × `PA15`) |
| **`row_1`** | `PA8` | Row 1 of each finger tower + `5-Way DOWN` |
| **`row_2`** | `PA9` | Row 2 of each finger tower + `5-Way LEFT` |
| **`row_3`** | `PA10` | Row 3 of each finger tower + `5-Way RIGHT` |
| **`row_4`** | `PB15` | Row 4 of each finger tower + `5-Way CENTER` |
| **`row_5`** | `PB3` | Side/Base buttons (`col_0..col_3`) + `AnalogStick_Click` (`col_4`) |
| **`axis_0` (Stick X)** | `PB1` (`ADC1_IN9`) | Horizontal analog thumbstick potentiometer (`VCC = 3.3V`, `GND = GND`) |
| **`axis_1` (Stick Y)** | `PB0` (`ADC1_IN8`) | Vertical analog thumbstick potentiometer (`VCC = 3.3V`, `GND = GND`) |
| **USB Data** | `PA11` (`D-`), `PA12` (`D+`) | Blue Pill Full-Speed USB lines |

> **Notes on `PA15`, `PB3`, `PB4`:** The firmware disables JTAG (`SWJ_NOJTAG`) while keeping SWD (`PA13` / `PA14`) active so `PA15`, `PB3`, and `PB4` operate as normal matrix GPIO pins.
>
> **Analog Thumbstick Notes:** Power the thumbstick potentiometers strictly from **`3.3V`** (never `5V`) for safe and accurate 12-bit ADC readings (`0–4095`). For `AnalogStick_Click` on standard thumbstick breakout boards, isolate the push switch so it connects between **`col_4` (`PB4`)** and **`row_5` (`PB3`)** through a `1N4148` diode (cathode toward `PB3`), rather than connecting to `GND`.
>
> **Optional Peripherals:** The optional SSD1306 OLED (`i2c_scl`/`i2c_sda`) and `ws2812` LED lines in `9R/replicazeron_schematics` are unused in this TinyUSB firmware build, which prioritizes low latency, Dual XInput/DirectInput protocols, and WebHID Flash EEPROM persistence.

### C. Module-by-Module Wiring Summary

| Module / Schematic Block | Column Pin | Row Pins (Diode Cathode → Row) |
| :--- | :--- | :--- |
| **LittleFinger** + `SideButtonLeft` | `PA7` (`col_0`) | `row_0..row_4` (`PA15, PA8, PA9, PA10, PB15`) + `SideButtonLeft` → `row_5` (`PB3`) |
| **RingFinger** + `Base Button` | `PA6` (`col_1`) | `row_0..row_4` (`PA15, PA8, PA9, PA10, PB15`) + `Base Button` → `row_5` (`PB3`) |
| **MiddleFinger** + `SideButtonRight` | `PA5` (`col_2`) | `row_0..row_4` (`PA15, PA8, PA9, PA10, PB15`) + `SideButtonRight` → `row_5` (`PB3`) |
| **IndexFinger** + `SideButtonThumb` | `PA4` (`col_3`) | `row_0..row_4` (`PA15, PA8, PA9, PA10, PB15`) + `SideButtonThumb` → `row_5` (`PB3`) |
| **Thumb `5-Way Digital` & `Click`** | `PB4` (`col_4`) | `Up→PA15`, `Down→PA8`, `Left→PA9`, `Right→PA10`, `Center→PB15`, `Stick Click→PB3` |

---

## 2. Flashing the Firmware (`.bin`) to STM32F103 Blue Pill

Download the pre-compiled firmware binary: [`firmware/replicazeron_reborn.bin`](firmware/replicazeron_reborn.bin).

### Flash Memory Layout (64 KB — Maple DFU)

| Region | Flash Address Range | Size | Purpose |
| :--- | :--- | :--- | :--- |
| Maple DFU Bootloader | `0x08000000 – 0x08001FFF` | 8 KB | DFU Bootloader (`1eaf:0003`) |
| Application Firmware | `0x08002000 – 0x0800EFFF` | 52 KB | `firmware/replicazeron_reborn.bin` (`VECT_TAB_OFFSET=0x2000U`, 53,248 B max) |
| Emulated Flash EEPROM | `0x0800F000 – 0x0800FFFF` | 4 KB | Ping-pong `2 × 2 KB` storage (Slot A: Pages 60–61 `0x0800F000`, Slot B: Pages 62–63 `0x0800F800`, `VTX3` + CRC32) |

> **Firmware Upgrade Reset Behavior:** Each EEPROM slot (`VTX3`) records an application Flash CRC32 build signature (`fw_build_sig`). Whenever a newly compiled `.bin` is flashed (including upgrades from older `VTX1`/`VTX2` layouts), settings automatically reset to factory defaults on first boot to prevent stale keymap/macro corruption.

### First-Time Setup (Blank Blue Pill Without Maple Bootloader)

This `.bin` file is compiled for application offset **`0x08002000`** to run on top of the **Maple DFU Bootloader (8 KB)** at `0x08000000`.
Because the STM32F103 does **not** have a factory USB DFU bootloader in ROM (the built-in `BOOT0=1, BOOT1=0` ROM mode only supports USART1 serial on `PA9`/`PA10`), a blank Blue Pill must have a Maple bootloader (such as `generic_boot20_pc13.bin`) flashed **once** to `0x08000000` using an ST-Link programmer (`SWD`) or a USB-to-TTL adapter (`BOOT0=1, BOOT1=0`).

### Entering DFU Bootloader Mode (`1eaf:0003`)

Use whichever method applies to your board state:

1. **Via `BOOT1` Jumper — No Application Firmware Required (Requires Maple Bootloader at `0x08000000`):**
   Use this for first-time `.bin` flashing (when `replicazeron_reborn.bin` is not installed yet) or to recover a board running other/unresponsive firmware:
   - Keep **`BOOT0 = 0`** and set the **`BOOT1` (`PB2`) jumper to `1`**.
   - Plug in the USB cable (or press **`RESET`**). On `generic_boot20_pc13.bin`, `BOOT1=1` holds the MCU in Perpetual DFU Mode (`1eaf:0003`)—and if `0x08002000` is completely empty, Maple DFU will also stay in DFU mode automatically.
   - After flashing with `dfu-util`, **move `BOOT1` back to `0`** and press **`RESET`** (or replug USB) so the Blue Pill boots into the keypad firmware instead of staying in DFU.
2. **Via Hardware Bootmagic (Requires this firmware already installed):**
   Unplug USB, **hold the `Esc` key (`PA7` × `PA15` / `col_0` × `row_0`)**, and plug the USB cable back in.
3. **Via WebHID (Requires this firmware already installed):**
   While connected, click the **DFU** button in the top-right header.

### Flashing with `dfu-util`

Once the device enumerates as Maple DFU (`VID:PID 1eaf:0003`), run (`-a 2` writes to `0x08002000` and `-R` resets the MCU automatically):

```bash
dfu-util -a 2 -d 1eaf:0003 -D firmware/replicazeron_reborn.bin -R
```

> **If flashing manually with ST-Link / STM32CubeProgrammer:**
> Set the target write address strictly to **`0x08002000`** (not `0x08000000`) and ensure the Maple DFU Bootloader remains installed at `0x08000000`.

---

## 3. Using the WebHID Configurator

Open the WebHID Configurator directly in a Chromium-based desktop browser (**Google Chrome** or **Microsoft Edge**) with no software installation required:

- **WebHID URL:** https://bardimsons.github.io/Replicazeron-Reborn/

### A. Connecting & EEPROM Sync
1. Plug your STM32F103 keypad into your PC.
2. Open the WebHID page in Chrome/Edge and click **Connect** in the top-right header.
3. Select **REPLICAZERON REBORN** in the browser device picker.
4. Once connected, WebHID automatically reads all stored settings (4 keymap layers, stick calibration, response curves, tap dance slots, and 4 macro timelines) from STM32 Flash EEPROM.
5. The **Synced** badge confirms settings are stored in STM32 Flash EEPROM (click it anytime to force an immediate EEPROM commit).

### B. **MAIN** Tab (Keymap Matrix & Live Switch Test)
- **Layer Selector (`L0 Base`, `L1 Fn`, `L2 Macro`, `L3 Util`):** Switch between layers.
- **Key Remapping (Auto-Listen Always Active):** Click any key, 5-way direction, or stick binding to open the Action Mode Modal. Auto-Listen arms immediately—press any physical key on your keyboard or click a key from the **Quick Keys** palette (`Modifier`, `Function`, `Navigation` + Special/System, `Layer`).
- **Action Modes:** Configure each key as `Standard`, `Combo` (modifiers + key), `P/R` (separate Press/Release actions), `Tap Dance`, `Rapid Fire`, or `Macro` (`M1..M4`).
- **Test Matrix Key:** Toggle **Test Matrix Key** to test physical switches live using STM32 hardware telemetry without opening remap modals. Click **Pins** to overlay matrix coordinates (`C0:R0`, etc.).

### C. **SETTING** Tab (Thumbstick & Calibration)
- **Stick Modes:** Choose **WASD (8-Way)**, **4-Way Cardinal**, **CAD Orbit-Pan**, or **Native Joystick** (XInput Xbox 360 / DirectInput). Switching between XInput and DirectInput automatically re-enumerates the USB device.
- **Calibration & Tuning:** Use **Calibrate Stick** to record resting center and full circular travel extents to STM32 Flash EEPROM, adjust `Mount Angle`, `Deadzone`, `Outer Deadzone`, `Response Curve`, `Spring Center`, `ADC Filter`, `Invert X / Invert Y`, and monitor the live **Circularity Test** (**Circular Gate** active by default).

### D. **MACRO** Tab (Flash EEPROM Timeline Editor)
- Edit up to 4 hardware macro slots (`Macro #1` – `Macro #4`), each supporting up to **100 steps** (`Record`, `Clear All`, `+ Press`, `+ Wait`, `+ Release`) and a custom name (up to 23 characters).
- In the **Action Mode Modal → Macro** tab, configure each macro slot's playback behavior using 4 mutually toggleable cycle options (stopping any looping macro immediately stops execution and releases all held keys):
  - **Cycle until button release:** Repeats continuously while the assigned macro key is held down.
  - **Cycle until other button clicked:** Repeats until any other keypad switch / thumbstick click is pressed (or pressing the same macro key stops it immediately).
  - **Cycle toggle:** Starts on press and stops/releases on the next press of the macro key.
  - **Cycle times:** Repeats a configurable number of cycles (`1–255`), defaulting to single-shot (`Once`) when all 4 cycle toggles are off.
- Click **Save** at the bottom-right corner of the Macro Timeline panel (or **Done** in the Action Mode Modal) to write your edited sequence, name, and cycle options directly to **STM32 Flash EEPROM** (all data is stored on the microcontroller without using browser `localStorage`).
