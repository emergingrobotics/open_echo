# RP2040 + TUSS4470 Standalone Board Feasibility

## Current Shield Design (Baseline)

The existing v002 shield is already a fairly complete board — not just a simple breakout. It has ~51 components across a 2-layer, 125x95mm PCB, including an STM32F103 MCU, CP2102N USB-UART bridge, the TUSS4470, power regulation, and configurable frequency jumpers. BOM cost is ~$15-25.

## What Changes for an RP2040 Standalone Board

### Removed (simplification)
- Arduino header footprint and shield form factor constraint
- STM32F103 MCU (replaced by RP2040)
- CP2102N USB-UART bridge (RP2040 has native USB)

### Added (new complexity)

| Subsystem | Components | Difficulty |
|---|---|---|
| RP2040 itself | QFN-56, 0.4mm pitch (finer than TUSS4470's QFN-20) | Medium-high — requires precision SMD assembly |
| External QSPI flash | W25Q16 (SOIC-8) + decoupling | Low — straightforward SPI wiring |
| 12MHz crystal | ABM8-272-T3 + 2x 15pF load caps | Low — but crystal routing is layout-sensitive |
| 3.3V LDO | NCP1117 or AP2112K + input/output caps | Low — replaces existing AMS1117-3.3 |
| 1.1V core supply | Internal to RP2040 (VREG), needs 1uF caps on VREG_IN/VREG_OUT | Low |
| USB-C connector | Connector + 2x 5.1K CC resistors + 2x 27R series resistors + ESD protection | Medium — differential pair routing required |
| RP2040 decoupling | ~6-8 additional 100nF caps (one per power pin pair) | Low — but eats board space |
| Boot/Reset buttons | 2 tactile switches + pull-ups | Trivial |

### Unchanged
- TUSS4470 and its entire analog front-end (capacitor banks, jumpers, filtering)
- Transducer connector and power input options (XT30, boost converter)
- Power protection (reverse polarity diode)

## Net Complexity Assessment

| Dimension | Shield v002 | RP2040 Standalone | Delta |
|---|---|---|---|
| Component count | ~51 | ~55-60 | Slight increase |
| ICs | 4 (AMS1117, STM32, CP2102N, TUSS4470) | 3 (LDO, RP2040, TUSS4470) + flash | Comparable |
| Finest pitch | 0.5mm (LQFP-48) | 0.4mm (QFN-56) | Harder |
| Layer count | 2 | 2 (possible, 4 preferred) | Potentially harder |
| USB routing | Simple UART-over-USB | Native USB differential pairs (90R impedance) | Harder |
| Board area | 125x95mm | ~60x50mm possible (no shield constraint) | Smaller |
| Analog sensitivity | Same | Same | Same |
| Assembly | JLCPCB-friendly | JLCPCB-friendly (all parts on LCSC) | Same |
| Firmware | STM32 HAL / Arduino | RP2040 SDK / Arduino-Pico | Different ecosystem |

## Key Risks

1. **QFN-56 at 0.4mm pitch** — Not hand-solderable. Requires reflow or JLCPCB assembly. This is the single biggest fabrication concern.

2. **USB differential pair routing** — Needs 90R impedance-matched traces with length matching within 0.5mm. On a 2-layer board this is achievable but requires attention. A 4-layer board makes it straightforward.

3. **ADC quality** — The RP2040's ADC is 12-bit / 500ksps (vs Arduino UNO's 10-bit / 75ksps). This is actually a significant upgrade, but the ADC_AVDD pin needs careful decoupling and a clean ground to avoid noise coupling from the TUSS4470 transmit pulses.

4. **Mixed analog/digital layout** — The TUSS4470 drives high-voltage transducer pulses (up to 28V) on the same board as 3.3V/1.1V digital logic. Ground plane partitioning between analog and digital sections is important. Easier on 4-layer.

## Verdict

**Moderate complexity. Very achievable.**

The RP2040 standalone board is roughly equivalent in difficulty to the existing shield design. You lose the CP2102N (simplification) but gain USB-C routing and the QFN-56 package (complications). The analog front-end is identical.

The hardest parts are:
- Getting the QFN-56 soldered (use JLCPCB assembly)
- USB differential pair routing (follow the pico-docs reference layout)
- Keeping the ADC clean near the TUSS4470 high-voltage output

A 2-layer board is possible but a **4-layer board** would make the power/ground planes and USB routing significantly easier for maybe $2-3 more per board at JLCPCB quantities.

The pico-docs include a minimal KiCad reference design for the RP2040 that can serve as a starting point, and the kicad-docs have design rule templates for 2-layer and 4-layer boards.
