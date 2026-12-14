# Multi-Node CAN-Based Vehicle Monitoring and Reverse Safety System

A three-node embedded systems prototype demonstrating real-time vehicle telemetry monitoring and driver safety alerts using the **Controller Area Network (CAN)** protocol on the **NXP LPC2129 (ARM7TDMI-S)** microcontroller. The system integrates digital engine-temperature sensing, interrupt-driven turn-signal indicators, forward/reverse drive-mode toggling, and ultrasonic rear-obstacle detection.

> **Project Scope:** This is an educational embedded systems prototype built for academic demonstration and learning purposes. It is not automotive-certified or safety-validated production hardware/software.

---

## Table of Contents
- [Aim & Project Overview](#aim--project-overview)
- [Key Features](#key-features)
- [System Architecture & Block Diagram](#system-architecture--block-diagram)
- [Node Explanations & Functional Breakdown](#node-explanations--functional-breakdown)
  - [Node 1: Main Node](#node-1--main-node)
  - [Node 2: Indicator Node](#node-2--indicator-node)
  - [Node 3: Reverse Alert Node](#node-3--reverse-alert-node)
- [Hardware & Software Requirements](#hardware--software-requirements)
- [Complete Pinout Connections](#complete-pinout-connections)
- [Sensor Operation & Mathematical Formulas](#sensor-operation--mathematical-formulas)
- [CAN Bus Protocol & Bit-Timing Configuration](#can-bus-protocol--bit-timing-configuration)
- [System Operating Sequence](#system-operating-sequence)
- [Step-by-Step Implementation Sequence](#step-by-step-implementation-sequence)
- [Repository Files](#repository-files)
- [Keil µVision Build & Flash Magic Guide](#keil-µvision-build--flash-magic-guide)
- [Testing & Verification Checklist](#testing--verification-checklist)
- [Limitations & Safety Notes](#limitations--safety-notes)
- [Future Improvements](#future-improvements)

---

## Aim & Project Overview

**Aim:** To develop a **Multi-Node CAN-Based Vehicle Monitoring and Reverse Safety System** that monitors engine temperature, controls vehicle turn indicators, and detects obstacles during reverse operation using ultrasonic sensing—enabling reliable real-time communication between multiple distributed nodes over the CAN protocol while providing visual and audible safety alerts to the driver.

The architecture consists of three independent **NXP LPC2129** microcontroller nodes connected to a shared differential CAN bus (`CANH` / `CANL`):
1. **Main Node (Central Master Controller):** Reads engine temperature via a DS18B20 1-Wire digital sensor, displays live vehicle telemetry on a character LCD (with custom CGRAM arrow symbols), processes falling-edge external interrupts for turn signals and drive mode, broadcasts CAN commands, and drives an active-low buzzer/LED hazard alarm.
2. **Indicator Node (Turn Signal Display Unit):** Listens on the CAN bus for indicator commands (`0x101`) and executes directional sequential LED animations across an 8-LED array (`P0.0`–`P0.7`).
3. **Reverse Alert Node (Rear Obstacle Sensing Unit):** Listens for the vehicle's driving mode (`0x102`). When in **Reverse Mode**, it triggers an HC-SR05 ultrasonic sensor, averages three distance readings, evaluates a `20 cm` safety threshold, and transmits distance and alert status (`0x201`) back to the Main Node.

---

## Key Features
- **Real-Time Engine Temperature Monitoring:** Digital 1-Wire temperature acquisition using the DS18B20 sensor (`ENG TEMP: XX.X°C`) with sensor-disconnect error detection (`sensor fail`).
- **Low-Latency Interrupt Controls:** Hardware external interrupts (`EINT0`, `EINT1`, `EINT2`) configured on falling edges via the Vectored Interrupt Controller (VIC) for responsive switch input handling.
- **Custom LCD Interface:** 8-bit parallel character LCD driver supporting integer, signed, float, hex, binary, and custom CGRAM directional indicator icons with blinking animation.
- **Sequential 8-LED Turn Indicators:** Active-low GPIO LED array providing smooth right-to-left (`'L'`) and left-to-right (`'R'`) sweeping animations.
- **Filtered Ultrasonic Reverse Sensing:** `Timer0`-based echo pulse-width measurement (`1 µs` tick resolution at `15 MHz` PCLK) with 3-sample averaging, `30,000`-iteration timeout protection, and a `20 cm` proximity alert threshold.
- **125 kbps CAN Bus Network:** On-chip LPC2129 CAN1 controller paired with MCP2551 physical transceivers and 120 Ω end-of-line termination resistors ($R_T$).

---

## System Architecture & Block Diagram

### Complete System Block Diagram
All three nodes interface with the shared differential CAN bus (`CANH` and `CANL`) through MCP2551 CAN transceivers, with 120 Ω termination resistors ($R_T$) placed at both physical ends of the bus.

![Complete System Block Diagram](blocck___diagram.png)

### High-Level Signal Topology

               [ MODE SW ]   [ L.I SW ]   [ R.I SW ]
                 (EINT0)       (EINT1)      (EINT2)
                 (P0.1)        (P0.3)       (P0.7)
                    │             │            │
                    ▼             ▼            ▼
     [DS18B20] ──► [       MAIN NODE (LPC2129)      ] ──► [ Character LCD (P0.8–P0.18) ]
      (P0.19)      [  MCP2551 CAN Transceiver (CC)  ] ──► [ Buzzer / LED (P0.20) ]
                                   ▲
                                   │
       CANH ───────────────────────┴─────────────────────────────── CANH  [RT: 120 Ω]
       CANL ───────────────────────┬─────────────────────────────── CANL  [RT: 120 Ω]
                                   │                 │
                                   ▼                 ▼
                   [ INDICATOR NODE (LPC2129)  ]   [ REVERSE ALERT NODE (LPC2129) ]
                   [  MCP2551 Transceiver (CC) ]   [  MCP2551 Transceiver (CC)    ]
                                   │                               │
                                   ▼                               ▼
                   [ 8-LED Indicator Array     ]   [ HC-SR05 Ultrasonic Sensor    ]
                   [      (P0.0 – P0.7)        ]   [  Trig: P0.20 | Echo: P0.19   ]
  
  ---

## Node Explanations & Functional Breakdown

### Node 1 — Main Node
**Role:** Central Control & Monitoring Unit (`main_node.c`, `interrupt.c`, `ds18b20.c`, `lcd.c`, `buzzer.c`)

![Main Node Explanation Diagram](main__node.png)

#### Hardware Interfaces & Functional Explanation
1. **Input Acquisition:**
   - **DS18B20 Engine Temperature Sensor (`P0.19`):** Continuously reads 16-bit raw temperature over the 1-Wire bus (`ReadTemp()`), extracts integer (`((int)temp) >> 4`) and `.0` / `.5` fractional resolution (`(((int)temp) & 0x08) ? '5' : '0'`), and prints `ENG TEMP:XX.X°C` on LCD Line 1 (or `sensor fail` if disconnected).
   - **External Interrupt Switches (`interrupt.c`):**
     - `MODE SW` (`P0.1` / `EINT0`, VIC Slot 0): Toggles drive mode between **Forward (`0`)** and **Reverse (`1`)**, setting `tx_flag = 2`.
     - `L.I SW` (`P0.3` / `EINT1`, VIC Slot 1): Toggles Left Indicator (`'L'` / `'S'`), setting `tx_flag = 1`.
     - `R.I SW` (`P0.7` / `EINT2`, VIC Slot 2): Toggles Right Indicator (`'R'` / `'S'`), setting `tx_flag = 1`.
2. **Local Output & Driver Alerts:**
   - **Character LCD (`P0.8–P0.18`):** Displays startup banner (`"Vehicle Safety And Monitoring System"`) for 2 seconds, followed by live engine temperature (Line 1), blinking custom CGRAM turn-signal arrows (`LEFT IND`, `RIGHT IND`, `IND OFF` on Line 2), current drive mode (`MODE: FORWARD` / `MODE: REVERSE` on Line 3), and obstacle distance/status (Line 4).
   - **Buzzer / Alarm Unit (`P0.20`):** Active-low warning output (`Buzzer_ON()` drives `P0.20` LOW; `Buzzer_OFF()` drives `P0.20` HIGH). Sounds automatically in Reverse mode whenever the received obstacle distance is less than `20 cm`.
3. **CAN Bus Communication (`MCP2551` + On-Chip CAN Controller):**
   - Encodes switch states and transmits CAN ID `0x101` (indicator command) and CAN ID `0x102` (drive mode) at `125 kbps`.
   - Listens for CAN ID `0x201` from the Reverse Alert Node to update `dist` and `reverse_alert`.

---

### Node 2 — Indicator Node
**Role:** Turn Signal Indicator Display Unit (`indicator_node.c`)

![Indicator Node Explanation Diagram](INDICATOR_NODE.png)

#### Hardware Interfaces & Functional Explanation
1. **CAN Bus Monitoring:**
   - The `MCP2551` transceiver converts differential `CANH`/`CANL` signals to logic levels for the LPC2129 on-chip CAN1 controller (`P0.25 / RD1`).
   - Continuously polls `C1GSR & RBS_BIT_READ` and reads incoming frames via `CAN1_Rx(&rx)`.
2. **Packet Decoding:**
   - Filters received frames for standard identifier `0x101` and extracts the 1-byte command from `rx.Data1` (`'L'`, `'R'`, or `'S'`).
3. **Scrolling Behavior & LED Control Logic (`P0.0`–`P0.7`):**
   - Drives an 8-LED array configured with **active-low** logic (`IO0DIR |= 0xFF`; `IO0CLR` turns an LED ON, `IO0SET` turns an LED OFF):
     - **Left Indication (`'L'`):** Scrolls one LED at a time sequentially from `P0.0` to `P0.7` (`70 ms` step delay).
     - **Right Indication (`'R'`):** Scrolls one LED at a time sequentially from `P0.7` to `P0.0` (`70 ms` step delay).
     - **Stop / Off (`'S'`):** Sets all output pins HIGH (`IO0SET = 0xFF`), turning all 8 LEDs OFF.

---

### Node 3 — Reverse Alert Node
**Role:** Obstacle Detection & Distance Warning Unit (`reverse_node.c`, `ultrasonic.c`)

![Reverse Alert Node Explanation Diagram](reverse_node.png)

#### Hardware Interfaces & Functional Explanation
1. **Mode-Gated Activation:**
   - Listens on the CAN bus for message ID `0x102` (`mode = rx.Data1`). During Forward mode (`mode == 0`), ultrasonic ranging remains idle; when `mode == 1` (**Reverse Mode**), obstacle sensing starts automatically.
2. **Ultrasonic Sensor Operation (`HC-SR05`):**
   - **Trigger (`P0.20`):** Sends a `10 µs` HIGH pulse (`send_pulse()`) to initiate a `40 kHz` ultrasonic burst.
   - **Echo Capture (`P0.19`):** Uses `Timer0` (`T0PR = 15`, giving `1 µs` resolution at `15 MHz` PCLK) to measure the `Echo` pulse duration (`read_echo()`), protected by a `30,000`-iteration timeout safeguard (returns `999` on echo failure).
   - **Distance Calculation:** Converts pulse width in microseconds to centimeters (`pulse / 58`, capped at `400 cm` maximum range) and averages **3 consecutive readings** (`(d1 + d2 + d3) / 3`) to eliminate noise spikes.
3. **Threshold Evaluation & CAN Broadcast:**
   - Compares the averaged distance against the `20 cm` safety threshold (`alert = (distance < 20) ? 1 : 0`).
   - Transmits a 2-byte frame (`DLC = 2`) on CAN ID `0x201` (`Data1 = distance`, `Data2 = alert`) through the `MCP2551` transceiver every `100 ms`.

---

## Hardware & Software Requirements

### Hardware Components
| Component | Quantity | Role / Specification |
| :--- | :---: | :--- |
| **NXP LPC2129 Microcontroller Board** | 3 | ARM7TDMI-S 32-bit MCU with on-chip CAN1 controller |
| **MCP2551 CAN Transceiver** | 3 | Converts MCU logic TX/RX to differential `CANH`/`CANL` |
| **DS18B20 Temperature Sensor** | 1 | Digital 1-Wire thermometer (`-55°C` to `+125°C`) |
| **HC-SR05 Ultrasonic Sensor** | 1 | Non-contact ultrasonic distance module (`2 cm`–`400 cm`) |
| **Character LCD (16x4 / 20x4)** | 1 | 8-bit parallel HD44780-compatible display on Main Node |
| **8-LED Array** | 1 | Active-low indicator LEDs on Indicator Node (`P0.0`–`P0.7`) |
| **Piezo Buzzer / Alert LED** | 1 | Active-low audible/visual warning on Main Node (`P0.20`) |
| **Tactile Push-Button Switches** | 3 | Mode SW (`P0.1`), Left Indicator (`P0.3`), Right Indicator (`P0.7`) |
| **120 Ω Termination Resistors ($R_T$)** | 2 | Placed across `CANH` and `CANL` at both ends of the bus |
| **USB-to-UART Converter** | 1 | Serial ISP programming interface for LPC2129 |

### Software & Development Tools
- **Programming Language:** Embedded C
- **IDE & Compiler:** Keil µVision (ARM Compiler)
- **Flashing Utility:** Flash Magic (via UART0 ISP bootloader)

---

## Complete Pinout Connections

### Main Node (`LPC2129`)
| LPC2129 Pin | Peripheral Signal | Direction | Description / Notes |
| :--- | :--- | :---: | :--- |
| **P0.8 – P0.15** | LCD `D0 – D7` | Output | 8-bit parallel LCD data bus (`LCD_DATA = 8`) |
| **P0.16** | LCD `RS` | Output | Register Select (`0` = Command, `1` = Data) |
| **P0.17** | LCD `EN` | Output | Enable latch strobe pulse |
| **P0.18** | LCD `RW` | Output | Read/Write select (driven `0` for write) |
| **P0.19** | DS18B20 `DQ` | Bidir | 1-Wire data bus (requires external `4.7 kΩ` pull-up) |
| **P0.20** | Buzzer / LED | Output | Active-low control (`IOCLR0` = ON, `IOSET0` = OFF) |
| **P0.1 / EINT0** | `MODE SW` | Input | Falling-edge IRQ (VIC Slot 0, Interrupt #14) |
| **P0.3 / EINT1** | `L.I SW` | Input | Falling-edge IRQ (VIC Slot 1, Interrupt #15) |
| **P0.7 / EINT2** | `R.I SW` | Input | Falling-edge IRQ (VIC Slot 2, Interrupt #16) |
| **P0.25 / RD1** | MCP2551 `RXD` | Input | Enabled via `PINSEL1 \|= 0x00040000` |
| **P0.24 / TD1** | MCP2551 `TXD` | Output | CAN1 transmit output |

### Indicator Node (`LPC2129`)
| LPC2129 Pin | Peripheral Signal | Direction | Description / Notes |
| :--- | :--- | :---: | :--- |
| **P0.0 – P0.7** | `LED 1 – LED 8` | Output | Active-low LED outputs (`IO0DIR \|= 0xFF`) |
| **P0.25 / RD1** | MCP2551 `RXD` | Input | Enabled via `PINSEL1 \|= 0x00040000` |
| **P0.24 / TD1** | MCP2551 `TXD` | Output | CAN1 transmit output |

### Reverse Alert Node (`LPC2129`)
| LPC2129 Pin | Peripheral Signal | Direction | Description / Notes |
| :--- | :--- | :---: | :--- |
| **P0.20** | HC-SR05 `Trig` | Output | `10 µs` high trigger pulse (`trr_pin = 20`) |
| **P0.19** | HC-SR05 `Echo` | Input | High pulse width captured via `Timer0` (`echo_pin = 19`) |
| **P0.25 / RD1** | MCP2551 `RXD` | Input | Enabled via `PINSEL1 \|= 0x00040000` |
| **P0.24 / TD1** | MCP2551 `TXD` | Output | CAN1 transmit output |

---

## Sensor Operation & Mathematical Formulas

### 1. DS18B20 1-Wire Digital Temperature Sensor (`ds18b20.c`)
- **Reset & Presence:** Pulls `P0.19` LOW for `478 µs`, releases HIGH, waits `54 µs`, and samples `IOPIN0` for the sensor's presence pulse.
- **Conversion & Readout:** Issues `0xCC` (**Skip ROM**) + `0x44` (**Convert T**), polls until conversion completes, issues a second reset + `0xCC` (**Skip ROM**) + `0xBE` (**Read Scratchpad**), and reads two bytes (`buff[0]` LSB and `buff[1]` MSB) into a 16-bit signed integer.

### 2. HC-SR05 Ultrasonic Ranging (`ultrasonic.c`)
- **Triggering:** Drives `P0.20` LOW for `2 µs`, HIGH for `10 µs`, then LOW.
- **Timer0 Measurement:** Configured with `T0PR = 15` (`1 µs` per tick at `15 MHz` PCLK). Measures the duration `Echo` (`P0.19`) remains HIGH (`T0TC`). If `Echo` fails to respond within `30,000` loop iterations, `dist_cal()` returns `999` as a fault code; valid distances are capped at `400 cm`.
- **Distance Calculation:**
$$\text{Distance (cm)} = \frac{\text{Echo Pulse Width }(\mu\text{s})}{58}$$

---

## CAN Bus Protocol & Bit-Timing Configuration

### Bit Timing (`can_defines.h`)
- **Peripheral Clock (`PCLK`):** `60 MHz`
- **CAN Baud Rate (`BIT_RATE`):** `125 kbps` (`125,000 bps`)
- **Time Quanta (`QUANTA`):** `16` (`BRP = 30`, Sample Point at `70%`, `SAM = 0`)
- **Acceptance Filter (`AFMR`):** `2` (Acceptance Filter Bypass enabled — all standard frames accepted by hardware and filtered by software `rx.ID`).

### Message Identifier Matrix
| CAN ID | Sender | Receiver | Frame Type | DLC | Byte 1 (`Data1`) | Byte 2 (`Data2`) | Description |
| :---: | :--- | :--- | :---: | :---: | :---: | :---: | :--- |
| **`0x101`** | Main Node | Indicator Node | Data (`RTR=0`) | `1` | `'L'`, `'R'`, or `'S'` | — | Left turn, Right turn, or Stop indicators |
| **`0x102`** | Main Node | Reverse Alert Node | Data (`RTR=0`) | `1` | `0` (Fwd) or `1` (Rev) | — | Vehicle drive mode state update |
| **`0x201`** | Reverse Alert Node | Main Node | Data (`RTR=0`) | `2` | Distance in cm (`0–255`) | `0` (Safe) or `1` (Alert) | Reverse obstacle distance & threshold flag |

---

## System Operating Sequence

    [ Power ON ] ──► [ Init GPIO, VIC Interrupts, LCD, Sensors & CAN1 (125 kbps) ]
                            │
                            ▼
    ┌─────────────────► [ MAIN LOOP ] ◄────────────────────────────────────────┐
    │                                                                          │
    │  [Main Node — main_node.c]                                               │
    │  ├── 1. Read DS18B20 temperature ──► Display "ENG TEMP:XX.X°C" (Line 1)  │
    │  ├── 2. Toggle blink & display indicator arrows + status (Line 2)        │
    │  ├── 3. Check tx_flag from EINT0/1/2 ──► Transmit CAN 0x101 or 0x102     │
    │  ├── 4. Poll CAN1 Rx buffer for ID 0x201 (distance & reverse_alert)      │
    │  └── 5. Update Line 3 (MODE) & Line 4 (DIST + ALERT/SAFE + Buzzer)       │
    │                                                                          │
    │  [Indicator Node — indicator_node.c]                                     │
    │  └── Poll CAN ID 0x101 ──► Execute 'L' (0→7), 'R' (7→0), or 'S' (OFF)    │
    │                                                                          │
    │  [Reverse Alert Node — reverse_node.c]                                   │
    │  └── Poll CAN ID 0x102 ──► If mode == 1:                                 │
    │        └── Average 3 HC-SR05 readings ──► Transmit CAN 0x201             │
    └──────────────────────────────────────────────────────────────────────────┘
  
  ---

## Step-by-Step Implementation Sequence

1. **Workspace Setup:** Create a dedicated project folder for each node.
2. **LCD Verification:** Test character, string, integer, and custom CGRAM character display routines (`lcd.c`).
3. **DS18B20 Sensor Bring-Up:** Verify 1-Wire reset/presence detection and display live engine temperature on the LCD (`ds18b20.c`).
4. **External Interrupts:** Verify falling-edge interrupts `EINT0`, `EINT1`, and `EINT2` (`interrupt.c`).
5. **Ultrasonic Sensor Bring-Up:** Validate `10 µs` trigger pulse generation and `Timer0` echo capture on the LCD (`ultrasonic.c`).
6. **CAN Loopback & Bus Verification:** Verify `Init_CAN1()`, `CAN1_Tx()`, and `CAN1_Rx()` at `125 kbps` (`can.c`).
7. **Full 3-Node Integration:** Compile and flash each node independently, then interconnect `CANH`, `CANL`, and common `GND` across all three boards.

---

## Repository Files

- **Common Drivers & Headers:**
  - `can.c`, `can.h`, `can_defines.h` — LPC2129 CAN1 controller initialization, transmission, and reception drivers
  - `defines.h` — Bit, nibble, and byte manipulation macros (`SETBIT`, `CLRBIT`, `WBYTE`, `RBIT`, etc.)
  - `delay.c`, `delay.h` — Software delay routines (`delay_us`, `delay_ms`, `delay_s`)
  - `types.h` — Portable fixed-width typedefs (`u8`, `s8`, `u16`, `s16`, `u32`, `s32`, `f32`, `d64`)
- **Main Node:**
  - `main_node.c` — Main application control loop, LCD UI formatting, and CAN coordinator
  - `interrupt.c` — VIC configuration and ISRs for `EINT0`, `EINT1`, and `EINT2`
  - `ds18b20.c`, `ds18b20.h` — 1-Wire protocol and DS18B20 temperature readout driver
  - `lcd.c`, `lcd.h`, `lcd_defines.h` — 8-bit character LCD driver and CGRAM custom character builder
  - `buzzer.c`, `buzzer.h` — Active-low piezo buzzer driver (`P0.20`)
- **Indicator Node:**
  - `indicator_node.c` — CAN listener and 8-LED directional indicator sequencer
- **Reverse Alert Node:**
  - `reverse_node.c` — Reverse-mode CAN listener, 3-sample averager, and proximity alert broadcaster
  - `ultrasonic.c` — HC-SR05 ultrasonic trigger and `Timer0` echo duration driver
- **Architecture & Node Diagrams:**
  - `Block__diagram.png` — Complete three-node CAN bus system block diagram
  - `MAIN_NODE.png` — Main Node internal block and functional diagram
  - `INDICATOR_NODE.png` — Indicator Node scrolling behavior and functional diagram
  - `REVESE_NODE.png` — Reverse Alert Node ultrasonic operation and functional diagram

---

## Keil µVision Build & Flash Magic Guide

1. **Create Three Separate Keil µVision Projects** targeting **NXP LPC2129**:
   - **Project 1 (`Main_Node`):** Add `main_node.c`, `interrupt.c`, `lcd.c`, `ds18b20.c`, `buzzer.c`, `can.c`, `delay.c` (plus startup file `Startup.s`).
   - **Project 2 (`Indicator_Node`):** Add `indicator_node.c`, `can.c`, `delay.c` (plus `Startup.s`).
   - **Project 3 (`Reverse_Alert_Node`):** Add `reverse_node.c`, `ultrasonic.c`, `can.c`, `delay.c` (plus `Startup.s`).
2. **Header Include Check:** In `lcd.c`, ensure `#include "DEFINES_MAJOR.h"` and `#include "MAJOR_LCD.h"` match `defines.h` and `lcd.h` in your project directory.
3. **Compile & Generate `.hex`:** Enable **Create HEX File** in *Options for Target $\rightarrow$ Output* and build each project.
4. **Flash via Flash Magic:** Connect each LPC2129 board via USB-to-UART, select **LPC2129**, choose the COM port, load the corresponding `.hex` file, and click **Start**.

---

## Testing & Verification Checklist

- [x] LCD boots and displays `"Vehicle Safety And Monitoring System"` for 2 seconds.
- [x] DS18B20 presence pulse detected; live temperature updates on Line 1 of the LCD.
- [x] `EINT0` toggles Forward/Reverse mode and sends CAN ID `0x102`.
- [x] `EINT1` and `EINT2` toggle Left/Right indicators and send CAN ID `0x101`.
- [x] Indicator Node scrolls LEDs (`P0.0`–`P0.7`) smoothly on `'L'` and `'R'` commands and turns all off on `'S'`.
- [x] Reverse Alert Node activates ultrasonic sensing only when `mode == 1`.
- [x] Obstacles closer than `20 cm` in Reverse mode trigger `ALERT` on Line 4 and activate the buzzer.
- [x] CAN bus operates reliably at `125 kbps` with shared ground and `120 Ω` end resistors.

---

## Limitations & Safety Notes
- **Educational Prototype:** Not validated or certified for real-world automotive safety deployment.
- **Voltage Level Compatibility:** Ensure 5 V peripherals (such as the HC-SR05 `Echo` output or 5 V DS18B20 pull-up) use proper voltage dividers or level shifters before connecting to 3.3 V LPC2129 GPIO pins.
- **Acoustic Reflections:** Ultrasonic sensors may experience missed echoes (`dist_cal()` returns `999`) on angled, soft, or narrow objects.

---

## Future Improvements
- **Proportional Proximity Beeping:** Modulate buzzer frequency based on obstacle distance (`< 10 cm` continuous tone, `10–20 cm` intermittent beep).
- **CAN Bus Diagnostics & Timeout Handling:** Add automatic CAN Bus-Off recovery and stale-data timeout detection on the Main Node.
- **Engine Over-Temperature Alarm:** Trigger visual/audible warnings when `ENG TEMP` exceeds a configurable safe threshold.
