# Multi-Node CAN-Based Vehicle Monitoring and Reverse Safety System

A three-node embedded systems prototype demonstrating vehicle-status monitoring and driver alerts using the Controller Area Network (CAN) protocol on the **NXP LPC2129 (ARM7 TDMI)** microcontroller. The system combines engine-temperature measurement, interrupt-driven directional indicators, forward/reverse mode selection, and ultrasonic reverse-obstacle detection.

> **Project Scope:** This is an educational embedded systems prototype, not production automotive safety equipment. It is not automotive-certified or safety-validated software.

---

## Contents
- [Project Overview](#project-overview)
- [Features](#features)
- [System Architecture](#system-architecture)
- [Node Responsibilities](#node-responsibilities)
  - [Node 1: Main Node](#node-1--main-node)
  - [Node 2: Indicator Node](#node-2--indicator-node)
  - [Node 3: Reverse Alert Node](#node-3--reverse-alert-node)
- [Hardware and Software Requirements](#hardware-and-software-requirements)
- [Pin Connections](#pin-connections)
- [Sensor Operation](#sensor-operation)
- [CAN Communication](#can-communication)
- [Operating Sequence](#operating-sequence)
- [Implementation Sequence](#implementation-sequence)
- [Repository Files](#repository-files)
- [Build and Flash Guide](#build-and-flash-guide)
- [Testing Checklist](#testing-checklist)
- [Limitations & Safety Notes](#limitations--safety-notes)
- [Future Improvements](#future-improvements)

---

## Project Overview

This project develops a **Multi-Node CAN-Based Vehicle Monitoring and Reverse Safety System** using three **NXP LPC2129** microcontroller nodes connected over a shared CAN bus network:
1. **Main Node (Central Control):** Monitors engine temperature via a DS18B20 1-Wire digital sensor, displays real-time status on a character LCD, handles external interrupt switches for turn signals and drive mode, and drives an active-low buzzer/LED hazard warning.
2. **Indicator Node (Turn Signals):** Listens for CAN indicator commands (`0x101`) and runs an 8-LED left/right sequential scrolling animation.
3. **Reverse Alert Node (Obstacle Detection):** Uses an HC-SR05 ultrasonic sensor to measure rear obstacle distance during reverse mode and broadcasts distance and proximity alert flags (`0x201`) over the CAN bus.

---

## Features
- **Central Telemetry Display:** Real-time engine temperature monitoring via DS18B20 1-Wire sensor and local character LCD with custom indicator symbols stored in CGRAM.
- **Interrupt-Driven Controls:** Falling-edge external interrupts (`EINT0`, `EINT1`, `EINT2`) for Mode selection, Left Indicator, and Right Indicator switches.
- **Directional Indicator Animations:** 8-LED sequential scrolling (`P0.0` to `P0.7` for Left Turn; `P0.7` to `P0.0` for Right Turn) driven via active-low GPIO outputs.
- **Ultrasonic Obstacle Sensing:** `Timer0`-based time-of-flight distance calculation with 3-sample averaging and a `20 cm` proximity alert threshold.
- **CAN Bus Communication:** Differential CAN communication using MCP2551 transceivers operating at **125 kbps** (`60 MHz` `PCLK`).
- **Multi-Level Warnings:** Visual LCD `ALERT` status and audible active-low buzzer warning when an obstacle is detected closer than `20 cm` while in reverse mode.

---

## System Architecture

### Complete System Block Diagram
The three LPC2129 nodes communicate over a shared differential CAN bus (`CANH` / `CANL`) terminated at both physical ends with 120 Ω resistors ($R_T$).

![Complete System Block Diagram](Block__diagram.png)

### High-Level Topology
```text
               [ MODE SW ]   [ L.I SW ]   [ R.I SW ]
                 (EINT0)       (EINT1)      (EINT2)
                    │             │            │
                    ▼             ▼            ▼
   [DS18B20] ──► [       MAIN NODE (LPC2129)      ] ──► [ Character LCD ]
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
                 [ 8-LED Indicator Array (P0.0–7)]   [ HC-SR05 Ultrasonic (P0.19/20)]
