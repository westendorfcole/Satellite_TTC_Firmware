# Satellite TTC Firmware: My Contribution

> Fork of [UVicSatelliteDesign/COMP_SLIP_TTC](https://github.com/UVicSatelliteDesign/COMP_SLIP_TTC). The club's original README is below.

**What this is:** firmware for the telemetry, tracking and command (TTC) radio on a CubeSat-class payload built by the UVic Satellite Design club in 2025. An STM32H743 microcontroller controls a TI CC1201 sub-GHz transceiver over SPI. The payload was meant to deploy from a student rocket and send images back to a ground station. 

**My role:** member of the 3-person TTC software sub-team. I owned the radio configuration and set up the firmware project.

## What I did

- **Set up the STM32CubeIDE project:** for the STM32H743 board that drives the radio ([my commits](https://github.com/UVicSatelliteDesign/COMP_SLIP_TTC/commits?author=westendorfcole))
- **Configured the CC1201 radio:** generated the register settings in TI SmartRF Studio and wrote 'CC1201_reg.h' (register addresses) and 'CC1201_simple_link_reg_config.c' (settings table). The configuration runs at **868 MHz, 2-GFSK modulation, 50 kbps and about ±25 kHz deviation**.
- **Worked on the C SPI driver** in 'CC1201_commands.c': register read and write, command strobes (reset, TX, RX, idle, FIFO flushes), TX/RX FIFO access, and radio state checks (MARCSTATE, RX/TX byte counts).

## Status

The firmware reached SPI testing against a CC1201 evaluation board. The satellite never successfully executed code, because the payload's wiring was not completed. The protocol design (packet framing, CRC-16 and retransmission) was documented but not yet implemented in this code.

**Stack:** C · STM32 HAL · SPI · STM32CubeIDE · TI SmartRF Studio

File names differ from the plan below; the driver is in Core/Src/CC1201_commands.c.

---

## Original club README: COMP_SLIP_TTC

---

## Goal
Use STM32 MCU to control the CC1201 transceiver via SPI, with radio settings configured using SmartRF Studio.

---

## Setup Overview

### 1. Export Radio Settings
- Use [SmartRF Studio 7](https://www.ti.com/tool/SMARTRFTM-STUDIO)
- Configure radio (frequency, modulation, packet length, etc.)
- Export register settings from "Register View" as C code
- Output:
    - `smartrf_settings.c`
    - `smartrf_settings.h`

### 2. Implement CC1201 SPI Driver
Driver must support:
- Read/write of registers
- Sending command strobes
- Packet TX/RX via FIFO

---

## File Structure
```text
/Drivers/
├── cc1201.c            # SPI driver implementation
├── cc1201.h            # Header with declarations
├── smartrf_settings.c  # Exported SmartRF register settings
└── smartrf_settings.h  # Header for SmartRF settings
/Core/
└── main.c              # Application entry point
```
---

## Git Strategy
- **Evan**: `feature/cc1201-driver`
- **Cole**: `feature/integration-main`
- Use **GitHub Issues** to track progress
- Submit **Pull Requests** for review before merging into `main`

---

## Additional Requirements
- **Interrupt handling** using `GDO0` / `GDO2` pins
- **FIFO usage**:
  - `CC1201_TXFIFO`
  - `CC1201_RXFIFO`
- **Status/error checking**:
  - `MARCSTATE`
  - `RXBYTES`
  - `TXBYTES`

---

## 🔗 Resources
- [CC120x User Guide (SWRU346)](https://www.ti.com/lit/ug/swru346b/swru346b.pdf)
- [CC1201 Datasheet](https://www.ti.com/lit/ds/symlink/cc1201.pdf)
- [TI CC120x Driver Examples (GitHub)](https://github.com/LSandler-TI/CC120x-Driver)
- [TI e2e Support Forums](https://e2e.ti.com/)
- [SmartRF Studio 7](https://www.ti.com/tool/SMARTRFTM-STUDIO)
- [STM32 HAL & SPI Documentation](https://www.st.com/en/embedded-software/stm32cube-mcu-packages.html)
