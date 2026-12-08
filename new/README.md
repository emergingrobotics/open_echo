# Open Echo Pico W Sonar Board

A standalone sonar board combining a Raspberry Pi Pico W with a TI TUSS4470 ultrasonic driver/receiver IC. Replaces the previous Arduino shield design with a single compact PCB that provides USB-C, WiFi/BLE, and direct transducer drive capability.

## What This Solves

The original Open Echo sonar system required an Arduino UNO, a custom shield PCB, an STM32F103 MCU, and a CP2102N USB-UART bridge. This design eliminates all of that by soldering a Pico W module directly onto a carrier board alongside the TUSS4470 analog front-end. The result is a self-contained sonar acquisition board with wireless data streaming.

## Hardware Requirements

- 1x Raspberry Pi Pico W (with castellated pads, not headers)
- 1x PCB fabricated from this project's KiCad files (JLCPCB 2-layer recommended)
- TUSS4470 and passive components per BOM.csv (JLCPCB assembly available for SMD parts)
- 1x Ultrasonic transducer (40kHz, 150kHz, or 200kHz depending on application)
- USB-C cable for programming and power
- Optional: XT30 cable for external VDRV supply (7-30V for higher transducer drive voltage)

## Power Supply Options

**USB only:** Plug in USB-C. VBUS provides +5V to the TUSS4470 VPWR and through the Pico W regulator for +3.3V. Set J4 jumper to position 1-2 (VBUS to VDRV).

**USB + external VDRV:** Connect USB-C for MCU power and logic. Connect 7-30V to J1 (XT30). Set J4 jumper to position 2-3 (VIN to VDRV). This allows higher transducer drive voltage for longer range.

## Jumper Configuration

Select the operating frequency by closing the appropriate jumper pairs:

| Target Frequency | Close These Jumpers | Leave Open |
|-----------------|-------------------|------------|
| 40 kHz | JP1 | JP3, JP4, JP5, JP6 |
| 150 kHz | JP1, JP5, JP6 | JP3, JP4 |
| 200 kHz | JP3, JP4 | JP1, JP5, JP6 |

JP2 is reserved for future 40kHz FLT tuning.

## Pin Connections

| Signal | Pico W GPIO | Function |
|--------|------------|----------|
| SPI SCK | GP18 | TUSS4470 clock |
| SPI MOSI | GP19 | TUSS4470 data in |
| SPI MISO | GP16 | TUSS4470 data out |
| SPI CS | GP17 | TUSS4470 chip select |
| IO1 | GP2 | Enable control |
| IO2 | GP3 | Burst trigger |
| VOUT | GP26 (ADC0) | Echo envelope signal |
| OUT3 | GP21 | Digital output |
| OUT4 | GP20 | Threshold detect |
| FLT | GP22 | Fault indicator |

GP0, GP1, GP4, GP5, GP6, GP7 are broken out to header J5 for expansion.

## Assembly Instructions

1. **SMD assembly first:** Have JLCPCB or equivalent assemble the TUSS4470 (QFN-20), capacitors, resistors, diodes, and LED. These are all on one side (top).

2. **Solder the Pico W:** Place the Pico W module face-down onto the castellated pad footprint. The USB-C connector should face the board edge. Solder all 40 castellated pads using a soldering iron with a fine tip, or use solder paste and hot air.

3. **Install through-hole components:** Solder J1 (XT30), J2 (transducer header), J4 (VDRV select), J5 (GPIO header), and JP1-JP6 (jumper headers).

4. **Configure jumpers:** Install jumper shunts on JP1-JP6 according to your transducer frequency.

5. **Connect transducer:** Wire your ultrasonic transducer to J2 (OUTA pin 1, OUTB pin 2).

## Firmware

The Pico W runs MicroPython or C/C++ firmware. SPI communication with the TUSS4470 uses the RP2040 hardware SPI0 peripheral. The PIO state machine on GP3 generates precise burst timing. ADC0 on GP26 samples the echo envelope at up to 500 kS/s.

Firmware from the existing Open Echo project is compatible with minor pin remapping. See the main repository for firmware source.

## Project Files

| File | Description |
|------|-------------|
| `open_echo_pico.kicad_pro` | KiCad 8.x project file |
| `open_echo_pico.kicad_sch` | Schematic |
| `components/` | Custom symbols and footprints |
| `BOM.csv` | Bill of materials with LCSC part numbers |
| `DESIGN.md` | Detailed design document with diagrams |
