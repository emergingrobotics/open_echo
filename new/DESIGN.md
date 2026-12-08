# Open Echo Pico W + TUSS4470 Standalone Sonar Board

## Design Document

### Overview

This board replaces the Arduino shield form factor (v002) with a standalone PCB that directly integrates a Raspberry Pi Pico W module via castellated pads. The TUSS4470 ultrasonic driver/receiver analog front-end is kept identical to the proven v002 design. The Pico W provides USB-C, 3.3V regulation, WiFi/BLE, and the RP2040 MCU, eliminating the STM32F103, CP2102N USB-UART bridge, and Arduino headers.

### Block Diagram

```mermaid
flowchart TB
    subgraph Power
        J1[XT30 VIN] --> D1[1N4001]
        D1 --> VIN_NET[VIN]
        VIN_NET --> J4[VDRV Select]
        J4 --> VDRV_NET[VDRV]
        VDRV_NET --> C6[2uF/40V]
        VDRV_NET --> C7[100nF/50V]
    end

    subgraph "Pico W Module (U2)"
        USB[USB-C] --> VBUS[VBUS +5V]
        VBUS --> REG[Onboard 3.3V Reg]
        REG --> V3V3[3V3_OUT]
        RP2040[RP2040 MCU]
        WIFI[CYW43439 WiFi/BLE]
    end

    subgraph "TUSS4470 (U1)"
        SPI_IF[SPI Interface]
        DRIVER[Ultrasonic Driver]
        LNA[Log Amplifier + LNA]
        THRESH[Threshold Detect]
    end

    subgraph "Analog Front-End"
        C5[330pF DC Block] --> INP[INP]
        JP_NET[Jumper Network] --> INN[INN]
        JP_FLT[FLT Capacitors] --> FLT_PIN[FLT]
    end

    subgraph "Transducer"
        J2[Transducer Connector]
    end

    VBUS --> |+5V| U1_VPWR[VPWR]
    V3V3 --> |+3V3| U1_VDD[VDD]
    RP2040 --> |SPI0: GP16-19| SPI_IF
    RP2040 --> |GP2| IO1
    RP2040 --> |GP3 PIO| IO2
    RP2040 --> |GP26 ADC0| VOUT
    RP2040 --> |GP20| OUT4
    RP2040 --> |GP21| OUT3
    RP2040 --> |GP22| FLT_PIN
    DRIVER --> |OUTA/OUTB| J2
    LNA --> |VOUT| VOUT
    VDRV_NET --> DRIVER
```

### RP2040 Pin Mapping

| RP2040 GPIO | Pico W Physical Pin | Net Name | TUSS4470 Pin | Function |
|-------------|-------------------|----------|-------------|----------|
| GP0 | 1 | - | - | Expansion (J5) |
| GP1 | 2 | - | - | Expansion (J5) |
| GP2 | 4 | IO1 | 7 | Enable control |
| GP3 | 5 | IO2 | 8 | Burst trigger (PIO) |
| GP4 | 6 | - | - | Expansion (J5) |
| GP5 | 7 | - | - | Expansion (J5) |
| GP6 | 9 | - | - | Expansion (J5) |
| GP7 | 10 | - | - | Expansion (J5) |
| GP16 | 21 | SDO | 6 | SPI0 RX (MISO) |
| GP17 | 22 | NCS | 3 | SPI0 CSn |
| GP18 | 24 | SCLK | 4 | SPI0 SCK |
| GP19 | 25 | SDI | 5 | SPI0 TX (MOSI) |
| GP20 | 26 | OUT4 | 19 | Threshold detect output |
| GP21 | 27 | OUT3 | 1 | Digital output |
| GP22 | 29 | FLT | 18 | Fault indicator |
| GP26 | 31 | VOUT | 9 | ADC0 echo signal |

### Power Architecture

```mermaid
flowchart LR
    subgraph "USB Power Path"
        USBC[USB-C] --> VBUS[VBUS 5V]
        VBUS --> PICO_REG[Pico W RT6150]
        PICO_REG --> V3V3[3.3V OUT]
    end

    subgraph "External Power Path"
        XT30[J1 XT30] --> D1_DIODE[D1 1N4001]
        D1_DIODE --> VIN[VIN 7-30V]
    end

    subgraph "VDRV Selection (J4)"
        VBUS --> |Pin 1| J4_SEL[J4 Center Pin 2]
        VIN --> |Pin 3| J4_SEL
        J4_SEL --> VDRV[VDRV to U1]
    end

    VBUS --> |Pin 20| VPWR[U1 VPWR]
    V3V3 --> |Pin 10| VDD[U1 VDD]
    VDRV --> C6_BP[C6 2uF + C7 100nF]
    C6_BP --> |Pin 17| VDRV_U1[U1 VDRV]

    subgraph "Indicators"
        VBUS --> R2_RES[R2 200R]
        R2_RES --> D2_LED[D2 Power LED]
        D2_LED --> GND
    end
```

### Frequency Selection Network

The TUSS4470 operating frequency is set by capacitors on the INN and FLT pins. Jumpers select which capacitors are in-circuit:

| Frequency | INN Capacitor | FLT Capacitor | Jumpers to Close |
|-----------|--------------|---------------|-----------------|
| 40 kHz | C1 (15nF) | - | JP1 |
| 150 kHz | C1 (15nF) + C9 (1nF) | C10 (8.2nF) | JP1, JP5, JP6 |
| 200 kHz | C4 (21.2nF) | C3 (3.2nF) | JP3, JP4 |

C5 (330pF) is always in-circuit as a DC blocking capacitor on INP. C2 (100nF) provides VDD bypass. C8 (10nF) provides VPWR bypass.

### Schematic Sections

**TUSS4470 (U1):** Centered at (120.65, 92.71). SPI signals (NCS, SCLK, SDI, SDO) connect to Pico W via global labels. IO1/IO2 for burst control. VOUT carries the echo envelope to ADC. OUTA/OUTB drive the transducer through J2. All GND pins (DGND/SGND/GND, pins 2/13/14) and exposed pad thermal vias (pins 21-30) connect to ground plane.

**Pico W (U2):** Centered at (227.33, 87.63). Pin 40 (VBUS) provides +5V to TUSS4470 VPWR. Pin 36 (3V3_OUT) provides +3V3 to TUSS4470 VDD. SPI0 on GP16-19. ADC0 on GP26 reads VOUT. GP2/GP3 control IO1/IO2. GP20/GP21/GP22 monitor OUT4/OUT3/FLT. Unused GPIO (GP0/GP1/GP4-GP7) break out to J5.

**Power (top-left):** J1 XT30 input with D1 reverse protection. J4 selects VDRV source between VBUS (+5V) and VIN. C6/C7 bypass VDRV. R2 + D2 form the power indicator.

### PCB Layout Guidance

- **Board size:** 60mm x 45mm, 2-layer (F.Cu, B.Cu)
- **Pico W placement:** Center-right, oriented with USB-C facing board edge. Maintain 16mm antenna keepout zone (no copper, no ground plane) around the Pico W antenna end.
- **TUSS4470 placement:** Center-left, thermal pad connected to ground plane with 9 thermal vias (0.3mm drill, 0.6mm pad).
- **Ground plane:** Solid pour on B.Cu. Star ground not required; single-point connection between analog and digital ground is sufficient due to the TUSS4470's internal ground structure.
- **Track widths:** 0.2mm signal, 0.5mm power (+5V, +3V3, VDRV), 1.0mm high-current (VIN, VDRV from XT30).
- **Transducer traces:** Keep OUTA/OUTB traces short and symmetric. Route on F.Cu only, no vias.
- **SPI traces:** Keep GP16-19 to TUSS4470 pins 3-6 short and parallel. Target < 25mm total length.

### Comparison: Shield v002 vs Pico W Standalone

| Feature | Shield v002 | Pico W Standalone |
|---------|------------|-------------------|
| MCU | STM32F103 (on Arduino) | RP2040 (on Pico W) |
| USB Interface | CP2102N USB-UART | Native USB on Pico W |
| Wireless | None | WiFi + BLE (CYW43439) |
| Form Factor | Arduino shield | Standalone 60x45mm |
| Voltage Reg | External (Arduino) | Onboard (Pico W RT6150) |
| Programming | SWD / UART bootloader | USB drag-and-drop / SWD |
| ADC Resolution | 12-bit (STM32) | 12-bit (RP2040) |
| SPI | Hardware SPI | Hardware SPI0 |
| PIO | No | Yes (burst timing) |
| Component Count | ~45 | ~25 |
| Cost (approx) | $25 + Arduino | $12 standalone |
