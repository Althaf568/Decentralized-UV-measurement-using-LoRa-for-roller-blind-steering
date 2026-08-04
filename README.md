# Decentralised UV Measurement using LoRa for Roller Blind Steering

Designing and implementing a decentralised, edge-based UV monitoring and automated roller blind control system using LoRa communication between two Raspberry Pi nodes.


## Overview

The system monitors real-time ultraviolet (UV) exposure and autonomously controls a roller blind based on measured UV intensity — without relying on cloud infrastructure. Intelligence is distributed across two nodes:

- **Sensor Station (Edge Node):** measures UV radiation and transmits readings via LoRa
- **Central Data System (CDS):** receives data, makes threshold-based blind control decisions, and displays status on a touchscreen HMI

## Problem & Motivation

Existing UV/shading control systems typically depend on cloud connectivity or centralized processing, increasing latency and creating a single point of failure. This project explores a fully decentralised alternative — combining local UV sensing, long-range low-power LoRa communication, and edge-based decision-making — so the system keeps working reliably even without external infrastructure, and reacts to UV exposure faster and more directly than time-schedule or ambient-light-based systems.

## Hardware Architecture

**Sensor Station**
- Raspberry Pi (B+) as the local processing unit
- GUVA-S12SD analog UV sensor (240–370 nm sensitivity range)
- ADS1115 16-bit ADC for precise digitisation of the sensor's analog output
- RFM95W LoRa transceiver (EU868 MHz band) for transmission

**Central Data System (CDS)**
- Raspberry Pi (B+) as the receiver/decision node
- RFM95W LoRa transceiver for reception and acknowledgements
- 3.5" TFT touchscreen HMI for live UV readings, system status, and configuration
- Drives the roller blind actuator based on threshold logic

Full electrical interfaces (SPI for LoRa, I2C for the ADC, GPIO for actuation/status LED) and schematics were designed in EasyEDA — see the report for detailed pinouts and circuit diagrams.

## Communication Protocol

- LoRa link in the EU868 ISM band, packet-based (UV_DATA, ACK/NACK, CONFIG packets)
- CRC-based integrity checking, with automatic retry on failed/missing acknowledgements
- Configurable update interval (default every 5 seconds)
- Target round-trip latency of ~1–2 seconds from measurement to blind actuation decision

## Software Architecture

Both nodes follow a state-machine driven design (Idle → Read → Process → Transmit → Wait_ACK → Error), with a dedicated error-handling subsystem for logging faults, retry management, and status LED signalling. The CDS software follows Clean Architecture principles — separation of concerns, hardware abstraction, and a modular communication layer — to keep sensing, decision logic, and the UI independently testable.

**Sensor Station pipeline:** read UV sensor via ADC → low-pass filter and offset-correct the signal → convert to a clamped UV Index (0–15) → package and transmit via LoRa → wait for acknowledgement, retrying on timeout.

**Central Data System pipeline:** receive and CRC-validate incoming packets → extract UV Index → apply threshold logic to open/close the blind → update the HMI → send acknowledgement back to the Sensor Station.

## Key Calculations

- **UV Index calibration:** `UV Index = (V_reading − offset) / α`, with α = 0.1 V, clamped to a 0–15 range
- **LoRa antenna length:** quarter-wave antenna calculated for the 868 MHz EU band, giving a length of ≈ 8.6 cm

## Verification & Testing

The system was validated through both simulation and physical hardware testing:
- **MATLAB/Simulink** simulation of the UV sensor model, motor controller, and motor plant to validate thresholding and actuation logic before hardware integration
- **GPIOSimulator** code-level simulation of motor angle, motor command, and UV value response curves
- **Physical test cases**, including: high/low UV input correctly opening/closing the blind, CRC errors correctly triggering a NACK, LoRa communication errors triggering error logging, and wiring faults at the Sensor Station correctly triggering a NACK — all passed

## Technologies Used

- **Hardware:** Raspberry Pi (B+) ×2, GUVA-S12SD UV sensor, ADS1115 ADC, RFM95W LoRa modules (SX1276-based), 3.5" TFT touchscreen
- **Communication:** LoRa (EU868 MHz), SPI, I2C
- **Simulation/Design:** MATLAB/Simulink, GPIOSimulator, EasyEDA (circuit schematics)
- **Software:** Python (Raspberry Pi), custom communication protocol with CRC/ACK/NACK handling

## Repository Structure

```
├── README.md
├── report/
│   └── Report.pdf 
├── sensor_station/
├── central_data_system/
```

## Author

**Althaf Rasheed Abubakkar**
M.Eng. Artificial Intelligence for Smart Sensors/Actuators, B.E. Mechatronics
[GitHub](https://github.com/Althaf568)
