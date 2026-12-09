# Multi-Node CAN-Based Vehicle Monitoring and Reverse Safety System

A three-node embedded systems prototype demonstrating real-time vehicle telemetry monitoring and driver safety alerts using the **Controller Area Network (CAN)** protocol on the **NXP LPC2129 (ARM7TDMI-S)** microcontroller. The system integrates digital engine-temperature sensing, interrupt-driven turn-signal indicators, forward/reverse drive-mode toggling, and ultrasonic rear-obstacle detection.

> **Project Scope:** This is an educational embedded systems prototype built for academic demonstration and learning purposes. It is not automotive-certified or safety-validated production hardware/software.

---

## Table of Contents
- [Aim & Project Overview](#aim--project-overview)
- [Key Features](#key-features)
- [System Architecture & Block Diagram](#system-architecture--block-diagram)
- [Detailed Node Responsibilities](#detailed-node-responsibilities)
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

![Complete System Block Diagram](Block__diagram.png)

### High-Level Signal Topology
```text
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
Detailed Node ResponsibilitiesNode 1 — Main NodeImplemented in main_node.c, interrupt.c, ds18b20.c, lcd.c, and buzzer.c.Startup Screen: Displays "Vehicle Safety And Monitoring System" on the LCD for 2 seconds at boot.Engine Temperature Monitoring (LCD Line 1): Calls ReadTemp() over the 1-Wire bus (P0.19). Extracts integer temperature (((int)temp) >> 4) and .0 / .5 resolution ((((int)temp) & 0x08) ? '5' : '0'), displaying ENG TEMP:XX.X°C (or sensor fail if ReadTemp() returns -1).Interrupt-Driven Switch Handling (interrupt.c):EINT0 (P0.1, VIC Slot 0): Toggles mode between 0 (Forward) and 1 (Reverse), setting tx_flag = 2 to transmit CAN ID 0x102.EINT1 (P0.3, VIC Slot 1): Toggles Left Indicator (indicator_cmd = 'L' or 'S'), setting tx_flag = 1 to transmit CAN ID 0x101.EINT2 (P0.7, VIC Slot 2): Toggles Right Indicator (indicator_cmd = 'R' or 'S'), setting tx_flag = 1 to transmit CAN ID 0x101.Indicator Status (LCD Line 2): Animates custom CGRAM arrow symbols (CharLCD(0) and CharLCD(1)) alongside LEFT IND, RIGHT IND, or IND OFF.Mode & Reverse Safety Alert (LCD Lines 3 & 4): Displays MODE: FORWARD or MODE: REVERSE. When in Reverse mode, reads CAN ID 0x201 (dist and reverse_alert). If dist < 20 cm, displays DIST:XXcm ALERT and activates the active-low buzzer (Buzzer_ON() on P0.20); otherwise displays SAFE and keeps the buzzer off (Buzzer_OFF()).Node 2 — Indicator NodeImplemented in indicator_node.c.CAN Reception: Continuously polls C1GSR & RBS_BIT_READ and reads incoming frames with CAN1_Rx(&rx). Filters for standard message ID 0x101 and stores rx.Data1 into indicator_cmd.LED Sequence Execution (P0.0–P0.7):'L' (Left Turn): Scrolls active-low LEDs sequentially from index 0 to 7 (IO0CLR = (1 << i)) with a 70 ms step delay.'R' (Right Turn): Scrolls active-low LEDs sequentially from index 7 to 0 (IO0CLR = (1 << i)) with a 70 ms step delay.'S' (Off): Drives all port pins high (IO0SET = 0xFF) to turn off all active-low LEDs.Node 3 — Reverse Alert NodeImplemented in reverse_node.c and ultrasonic.c.Mode Synchronization: Listens for CAN ID 0x102 from the Main Node (mode = rx.Data1). Ultrasonic ranging remains idle during Forward mode (mode == 0) and activates only in Reverse mode (mode == 1).3-Sample Averaged Ranging: Calls dist_cal() three times and computes (d1 + d2 + d3) / 3 to stabilize readings against acoustic noise.Threshold Logic & CAN Broadcast: Sets alert = 1 if distance < 20 cm (alert = 0 otherwise) and transmits a 2-byte data frame (DLC = 2) on CAN ID 0x201 (Data1 = distance, Data2 = alert) every 100 ms.Hardware & Software RequirementsHardware ComponentsComponentQuantityRole / SpecificationNXP LPC2129 Microcontroller Board3ARM7TDMI-S 32-bit MCU with on-chip CAN1 controllerMCP2551 CAN Transceiver3Converts MCU logic TX/RX to differential CANH/CANLDS18B20 Temperature Sensor1Digital 1-Wire thermometer (-55°C to +125°C)HC-SR05 Ultrasonic Sensor1Non-contact ultrasonic distance module (2 cm–400 cm)Character LCD (16x4 / 20x4)18-bit parallel HD44780-compatible display on Main Node8-LED Array1Active-low indicator LEDs on Indicator Node (P0.0–P0.7)Piezo Buzzer / Alert LED1Active-low audible/visual warning on Main Node (P0.20)Tactile Push-Button Switches3Mode SW (P0.1), Left Indicator (P0.3), Right Indicator (P0.7)120 Ω Termination Resistors ($R_T$)2Placed across CANH and CANL at both ends of the busUSB-to-UART Converter1Serial ISP programming interface for LPC2129Software & Development ToolsProgramming Language: Embedded CIDE & Compiler: Keil µVision (ARM Compiler)Flashing Utility: Flash Magic (via UART0 ISP bootloader)Complete Pinout ConnectionsMain Node (LPC2129)LPC2129 PinPeripheral SignalDirectionDescription / NotesP0.8 – P0.15LCD D0 – D7Output8-bit parallel LCD data bus (LCD_DATA = 8)P0.16LCD RSOutputRegister Select (0 = Command, 1 = Data)P0.17LCD ENOutputEnable latch strobe pulseP0.18LCD RWOutputRead/Write select (driven 0 for write)P0.19DS18B20 DQBidir1-Wire data bus (requires external 4.7 kΩ pull-up)P0.20Buzzer / LEDOutputActive-low control (IOCLR0 = ON, IOSET0 = OFF)P0.1 / EINT0MODE SWInputFalling-edge IRQ (VIC Slot 0, Interrupt #14)P0.3 / EINT1L.I SWInputFalling-edge IRQ (VIC Slot 1, Interrupt #15)P0.7 / EINT2R.I SWInputFalling-edge IRQ (VIC Slot 2, Interrupt #16)P0.25 / RD1MCP2551 RXDInputEnabled via PINSEL1 |= 0x00040000P0.24 / TD1MCP2551 TXDOutputCAN1 transmit outputIndicator Node (LPC2129)LPC2129 PinPeripheral SignalDirectionDescription / NotesP0.0 – P0.7LED 1 – LED 8OutputActive-low LED outputs (IO0DIR |= 0xFF)P0.25 / RD1MCP2551 RXDInputEnabled via PINSEL1 |= 0x00040000P0.24 / TD1MCP2551 TXDOutputCAN1 transmit outputReverse Alert Node (LPC2129)LPC2129 PinPeripheral SignalDirectionDescription / NotesP0.20HC-SR05 TrigOutput10 µs high trigger pulse (trr_pin = 20)P0.19HC-SR05 EchoInputHigh pulse width captured via Timer0 (echo_pin = 19)P0.25 / RD1MCP2551 RXDInputEnabled via PINSEL1 |= 0x00040000P0.24 / TD1MCP2551 TXDOutputCAN1 transmit outputSensor Operation & Mathematical Formulas1. DS18B20 1-Wire Digital Temperature Sensor (ds18b20.c)Reset & Presence: Pulls P0.19 LOW for 478 µs, releases HIGH, waits 54 µs, and samples IOPIN0 for the sensor's presence pulse.Conversion & Readout: Issues 0xCC (Skip ROM) + 0x44 (Convert T), polls until conversion completes, issues a second reset + 0xCC (Skip ROM) + 0xBE (Read Scratchpad), and reads two bytes (buff[0] LSB and buff[1] MSB) into a 16-bit signed integer.2. HC-SR05 Ultrasonic Ranging (ultrasonic.c)Triggering: Drives P0.20 LOW for 2 µs, HIGH for 10 µs, then LOW.Timer0 Measurement: Configured with T0PR = 15 (1 µs per tick at 15 MHz PCLK). Measures the duration Echo (P0.19) remains HIGH (T0TC). If Echo fails to respond within 30,000 loop iterations, dist_cal() returns 999 as a fault code; valid distances are capped at 400 cm.Distance Calculation:$$\text{Distance (cm)} = \frac{\text{Echo Pulse Width }(\mu\text{s})}{58}$$CAN Bus Protocol & Bit-Timing ConfigurationBit Timing (can_defines.h)Peripheral Clock (PCLK): 60 MHzCAN Baud Rate (BIT_RATE): 125 kbps (125,000 bps)Time Quanta (QUANTA): 16 (BRP = 30, Sample Point at 70%, SAM = 0)Acceptance Filter (AFMR): 2 (Acceptance Filter Bypass enabled — all standard frames accepted by hardware and filtered by software rx.ID).Message Identifier MatrixCAN IDSenderReceiverFrame TypeDLCByte 1 (Data1)Byte 2 (Data2)Description0x101Main NodeIndicator NodeData (RTR=0)1'L', 'R', or 'S'—Left turn, Right turn, or Stop indicators0x102Main NodeReverse Alert NodeData (RTR=0)10 (Fwd) or 1 (Rev)—Vehicle drive mode state update0x201Reverse Alert NodeMain NodeData (RTR=0)2Distance in cm (0–255)0 (Safe) or 1 (Alert)Reverse obstacle distance & threshold flagSystem Operating SequencePlaintext[ Power ON ] ──► [ Init GPIO, VIC Interrupts, LCD, Sensors & CAN1 (125 kbps) ]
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
Step-by-Step Implementation SequenceWorkspace Setup: Create a dedicated project folder for each node.LCD Verification: Test character, string, integer, and custom CGRAM character display routines (lcd.c).DS18B20 Sensor Bring-Up: Verify 1-Wire reset/presence detection and display live engine temperature on the LCD (ds18b20.c).External Interrupts: Verify falling-edge interrupts EINT0, EINT1, and EINT2 (interrupt.c).Ultrasonic Sensor Bring-Up: Validate 10 µs trigger pulse generation and Timer0 echo capture on the LCD (ultrasonic.c).CAN Loopback & Bus Verification: Verify Init_CAN1(), CAN1_Tx(), and CAN1_Rx() at 125 kbps (can.c).Full 3-Node Integration: Compile and flash each node independently, then interconnect CANH, CANL, and common GND across all three boards.Repository FilesCommon Drivers & Headers:can.c, can.h, can_defines.h — LPC2129 CAN1 controller initialization, transmission, and reception driversdefines.h — Bit, nibble, and byte manipulation macros (SETBIT, CLRBIT, WBYTE, RBIT, etc.)delay.c, delay.h — Software delay routines (delay_us, delay_ms, delay_s)types.h — Portable fixed-width typedefs (u8, s8, u16, s16, u32, s32, f32, d64)Main Node:main_node.c — Main application control loop, LCD UI formatting, and CAN coordinatorinterrupt.c — VIC configuration and ISRs for EINT0, EINT1, and EINT2ds18b20.c, ds18b20.h — 1-Wire protocol and DS18B20 temperature readout driverlcd.c, lcd.h, lcd_defines.h — 8-bit character LCD driver and CGRAM custom character builderbuzzer.c, buzzer.h — Active-low piezo buzzer driver (P0.20)Indicator Node:indicator_node.c — CAN listener and 8-LED directional indicator sequencerReverse Alert Node:reverse_node.c — Reverse-mode CAN listener, 3-sample averager, and proximity alert broadcasterultrasonic.c — HC-SR05 ultrasonic trigger and Timer0 echo duration driverArchitecture & Node Diagrams:Block__diagram.png — Complete three-node CAN bus system block diagramMAIN_NODE.png — Main Node internal block and functional diagramINDICATOR_NODE.png — Indicator Node scrolling behavior and functional diagramREVESE_NODE.png — Reverse Alert Node ultrasonic operation and functional diagramKeil µVision Build & Flash Magic GuideCreate Three Separate Keil µVision Projects targeting NXP LPC2129:Project 1 (Main_Node): Add main_node.c, interrupt.c, lcd.c, ds18b20.c, buzzer.c, can.c, delay.c (plus startup file Startup.s).Project 2 (Indicator_Node): Add indicator_node.c, can.c, delay.c (plus Startup.s).Project 3 (Reverse_Alert_Node): Add reverse_node.c, ultrasonic.c, can.c, delay.c (plus Startup.s).Header Include Check: In lcd.c, ensure #include "DEFINES_MAJOR.h" and #include "MAJOR_LCD.h" match defines.h and lcd.h in your project directory.Compile & Generate .hex: Enable Create HEX File in Options for Target $\rightarrow$ Output and build each project.Flash via Flash Magic: Connect each LPC2129 board via USB-to-UART, select LPC2129, choose the COM port, load the corresponding .hex file, and click Start.Testing & Verification Checklist[x] LCD boots and displays "Vehicle Safety And Monitoring System" for 2 seconds.[x] DS18B20 presence pulse detected; live temperature updates on Line 1 of the LCD.[x] EINT0 toggles Forward/Reverse mode and sends CAN ID 0x102.[x] EINT1 and EINT2 toggle Left/Right indicators and send CAN ID 0x101.[x] Indicator Node scrolls LEDs (P0.0–P0.7) smoothly on 'L' and 'R' commands and turns all off on 'S'.[x] Reverse Alert Node activates ultrasonic sensing only when mode == 1.[x] Obstacles closer than 20 cm in Reverse mode trigger ALERT on Line 4 and activate the buzzer.[x] CAN bus operates reliably at 125 kbps with shared ground and 120 Ω end resistors.Limitations & Safety NotesEducational Prototype: Not validated or certified for real-world automotive safety deployment.Voltage Level Compatibility: Ensure 5 V peripherals (such as the HC-SR05 Echo output or 5 V DS18B20 pull-up) use proper voltage dividers or level shifters before connecting to 3.3 V LPC2129 GPIO pins.Acoustic Reflections: Ultrasonic sensors may experience missed echoes (dist_cal() returns 999) on angled, soft, or narrow objects.Future ImprovementsProportional Proximity Beeping: Modulate buzzer frequency based on obstacle distance (< 10 cm continuous tone, 10–20 cm intermittent beep).CAN Bus Diagnostics & Timeout Handling: Add automatic CAN Bus-Off recovery and stale-data timeout detection on the Main Node.Engine Over-Temperature Alarm: Trigger visual/audible warnings when ENG TEMP exceeds a configurable safe threshold.<FollowUp label="Want me to generate a clean .gitignore file for your Keil µVision build outputs?" query="Yes, give me only the .gitignore file content to paste into GitHub."/>
