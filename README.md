# OPLA — Smart Perfume Diffuser with Ring Light

> **Portfolio showcase.** This repository describes the product and my role in it. The firmware was built for a commercial client, so no source code is published here.

## Overview
OPLA is a heated perfume diffuser with an integrated LED ring light, built for a US client. It runs on the **CH552T**, a low-cost 8051-core microcontroller with only a few KB of RAM, so the firmware had to be lean and carefully tuned.

## My Role
I developed and debugged the complete firmware and brought up PCB revision V7.2.

## System Architecture

```mermaid
flowchart TB
    subgraph MCU["CH552T (8051)"]
        CTRL[Main control loop]
        WDT[Hardware watchdog]
    end
    T1[Touch button 1<br/>Diffuser] --> CTRL
    T2[Touch button 2<br/>Ring light] --> CTRL
    NTC[NTC thermistor] -- ADC --> CTRL
    CTRL -- MOSFET --> H[Heater]
    CTRL -- "Shift register (74HC595)" --> R[LED ring]
    CTRL -- "Software PWM" --> L[Diffuser / light intensity]
    WDT --- CTRL
```

## Key Features
- **Two independently controlled channels:** the diffuser and the ring light.
- **Capacitive touch UI:** tap to cycle intensity, hold for 2 seconds to toggle power, and button backlight that turns off after 5 seconds.
- **Closed-loop heater control** using an NTC thermistor.
- **LED ring** driven through a 74HC595 shift register.
- **Hardware watchdog** configured through direct SFR register access, so the device recovers if the firmware hangs.

## Engineering Highlights
- **Temperature without floating point:** the SDCC/8051 toolchain has no practical `float`/`log()`. Two approaches, a Padé approximation and a logarithm series, were not accurate enough. I replaced them with a **lookup table with linear interpolation**, which gave accurate readings in integer math.
- **Heater startup bug:** the heater MOSFET defaulted to ON at power-up, so the NTC was reading the heater's temperature instead of the actual temperature. I found and fixed this.
- **Hardware/schematic verification:** I traced the pin map against the KiCad schematic and corrected the NTC's ADC channel.
- **Working within SDCC (C89) constraints:** no C++ enums, all variables declared at the top of scope, and custom helpers for string output.

## Tech Stack
CH552T (8051) · SDCC / ch55xduino · Embedded C (C89) · KiCad (schematic review)

## Status
A single prototype unit was built (PCB V7.2).

---
*Shared for portfolio purposes only.*
