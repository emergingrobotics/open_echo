# Open Echo Electronics Design

## Project Overview

Open Echo is an open-source SONAR development stack for building sonar systems. The core hardware is an Arduino shield based on the **Texas Instruments TUSS4470** ultrasonic driver/receiver IC.

## Electronics Required to Measure Transducer Output

The system requires these key electronics:

### 1. TUSS4470 Ultrasonic Driver/Receiver IC (U1)

The heart of the system. This IC handles:
- **Transmit**: Generates burst pulses to drive the piezoelectric transducer (40kHz - 1MHz)
- **Receive**: Amplifies and filters returning echoes
- **Built-in LNA** (Low Noise Amplifier): Configurable gain (10V/V, 12.5V/V, 15V/V, 20V/V)
- **Bandpass filter**: Rejects out-of-band noise
- **Threshold detection**: Hardware comparator output on O4 pin

### 2. Analog Signal Conditioning

The filtering capacitors are critical for proper operation:

| Component | Value | Purpose |
|-----------|-------|---------|
| cINN capacitors | Frequency-dependent | Input coupling to match transducer frequency |
| cFLT capacitors | Frequency-dependent | Sets bandpass filter center frequency |
| C5 | 330pF, 40V | DC blocking |
| C6 | 2uF, 40V | Power supply decoupling |

Jumpers JP1-JP6 select between preset capacitor values for 40kHz, 150kHz, 200kHz, or custom frequencies.

### 3. ADC (Analog-to-Digital Converter)

The Arduino UNO's built-in 10-bit ADC samples the filtered echo signal:
- Connected to analog pin A0
- Configured for ~75kHz sampling rate (13.2us per sample)
- Free-running mode with prescaler=16 for speed
- 8-bit resolution used (10-bit >> 2)

```cpp
// ADC configuration from TUSS4470_arduino.ino
ADCSRA = (1 << ADEN) | (1 << ADPS2);  // 1 MHz ADC clock
ADMUX = (1 << REFS0);                  // AVcc reference
ADCSRA |= (1 << ADATE);                // Free-running mode
```

### 4. Power Supply

Three options for driving the transducer:
- **VIN pin**: Up to 12V through Arduino
- **XT30 connector**: Up to 28V for higher power transducers
- **MT3608 boost converter**: Steps 5V USB up to 20-22V

### 5. SPI Communication

Arduino communicates with TUSS4470 via SPI:
- CS: Pin 10
- MOSI/MISO: Standard SPI pins
- Clock divider 16 (1MHz SPI clock)
- Mode 1 (CPOL=0, CPHA=1)

## Signal Chain Block Diagram

```
┌──────────────┐     ┌──────────────┐     ┌───────────────┐     ┌────────────┐
│  Transducer  │────>│   TUSS4470   │────>│  Arduino ADC  │────>│  USB/UART  │
│  (PZT)       │     │              │     │  (A0, 10-bit) │     │  to PC     │
└──────────────┘     │  - Driver    │     └───────────────┘     └────────────┘
       ^             │  - LNA       │            │
       │             │  - BPF       │            │
       └─────────────│  - Threshold │────────────┘
         TX burst    └──────────────┘      Threshold interrupt (O4->D2)
```

## Key Measurements

| Parameter | Value |
|-----------|-------|
| Sample rate | ~75 kHz (13.2us/sample) |
| Samples per frame | 1800 (Arduino UNO) / 12000 (R4) |
| Frame time | ~24ms |
| Range in water | ~18m (at 1500 m/s sound speed) |
| Frequency range | 40kHz - 1MHz |
| Max driver voltage | 28V |

## Bill of Materials (Key Components)

From the production BOM:

| Designator | Value | Purpose |
|------------|-------|---------|
| U1 | TUSS4470TRTJR | Ultrasonic driver/receiver IC |
| C1 | 15nF | Filter capacitor |
| C2 | 106nF | Filter capacitor |
| C3 | 3.2nF | Filter capacitor |
| C4 | 21.2nF | Filter capacitor |
| C5 | 330pF, 40V | DC blocking |
| C6 | 2uF, 40V | Power decoupling |
| C7 | 100nF, 50V | Bypass capacitor |
| C8 | 10nF | Filter capacitor |
| C9 | 1nF | Filter capacitor |
| C10 | 8.2nF | Filter capacitor |
| D1 | 1N4001 | Reverse polarity protection |
| R1 | 10 ohm | Current limiting |
| R2 | 200 ohm | LED current limiting |
| R3 | 330 ohm | LED current limiting |
| R4 | 1k ohm | Pull-up/down |
| R5 | 2.2k ohm | Pull-up/down |
| J1 | XT30 connector | High voltage input |

## Minimal Electronics for DIY Measurement

If building from scratch, you need:

1. **TUSS4470TRTJR** (QFN-20 package) - ~$5
2. **Matching capacitors** for your transducer frequency
3. **Decoupling capacitors** (100nF, 2uF)
4. **Arduino UNO** or compatible MCU with 10-bit ADC
5. **Power supply** matching transducer requirements
6. **Piezoelectric transducer** (40kHz parking sensor is cheapest at ~$5)

The TUSS4470 handles most of the signal conditioning internally, making this a relatively simple front-end compared to discrete designs.

## TUSS4470 Register Configuration

Key registers configured by the firmware:

| Register | Value | Purpose |
|----------|-------|---------|
| 0x10 | FILTER_FREQUENCY_REGISTER | Bandpass filter center frequency |
| 0x13 | 0x01 | LNA gain (10V/V) |
| 0x16 | 0x0F | Enable VDRV output |
| 0x17 | THRESHOLD_VALUE | Threshold detection level |
| 0x1A | 0x0F | Burst pulse count (16 pulses) |
| 0x1B | 0x01/0x00 | Start/stop ToF measurement |

## Filter Frequency Options

| Register Value | Frequency | Typical Use |
|----------------|-----------|-------------|
| 0x00 | 40 kHz | Car parking sensors |
| 0x09 | 68 kHz | Raymarine CPT-S secondary |
| 0x10 | 100 kHz | DIY transducers |
| 0x18 | 151 kHz | Muebau transducer |
| 0x1E | 200 kHz | Raymarine CPT-S, bathymetry |

See [TUSS4470 Datasheet Table 7.1](https://www.ti.com/lit/ds/symlink/tuss4470.pdf) for complete register documentation.

## Sourcing the TUSS4470

The key IC (TUSS4470TRTJR, QFN-20 package) is available from these distributors:

| Distributor | Link | Notes |
|-------------|------|-------|
| DigiKey | [TUSS4470TRTJR](https://www.digikey.com/en/products/detail/texas-instruments/TUSS4470TRTJR/11502045) | Ships same day |
| LCSC Electronics | [C1855776](https://www.lcsc.com/product-detail/C1855776.html) | From ~$2, integrates with JLCPCB assembly |
| Arrow | [TUSS4470TRTJR](https://www.arrow.com/en/products/tuss4470trtjr/texas-instruments) | Extended same-day shipping |
| JLCPCB Parts | [C1855776](https://jlcpcb.com/partdetail/TexasInstruments-TUSS4470TRTJR/C1855776) | Available for JLCPCB SMT assembly |
| TI.com | [TUSS4470TRTJR](https://www.ti.com/product/TUSS4470/part-details/TUSS4470TRTJR) | Direct from manufacturer |

The QFN-20 package is difficult to hand-solder. JLCPCB assembly with parts sourced from LCSC is a practical option for small quantities.

## References

- [TUSS4470 Datasheet](https://www.ti.com/lit/ds/symlink/tuss4470.pdf)
- [Open Echo GitHub Repository](https://github.com/Neumi/open_echo)
- [Getting Started Guide](TUSS4470_shield_002/README.md)
