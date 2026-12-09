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
...
