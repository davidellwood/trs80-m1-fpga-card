# Parts lists (rev 2 boards)

One list per board, taken from the KiCad schematics on 2026-12-06. Every part is through-hole. Each board folder also has the raw KiCad export as `<board>_bom.csv`, grouped by value and footprint, for pasting into a supplier's BOM tool.

To regenerate a CSV after a schematic change (example for the bridge card):

```bash
kicad-cli sch export bom --fields "Reference,Value,Footprint,${QUANTITY},Description" --group-by Value,Footprint --ref-range-delimiter "" -o hardware/card-bridge/trs80_card_bridge_bom.csv hardware/card-bridge/trs80_card_bridge.kicad_sch
```

**Common notes**
- **Resistors:** ¼ W metal film, 1 %, 10.16 mm (0.4") lead spacing.
- **Ceramic capacitors:** 100 nF, 50 V, X7R, 5 mm lead spacing.
- **Electrolytics:** 10 V or higher, radial.
- **Resistor networks:** bussed (common pin 1) SIP. SIP-5 = 4 resistors, SIP-9 = 8, SIP-11 = 10.
- **Logic:** HCT parts must be HCT (TTL input levels), not plain HC, except the 74HC07 and CD74HC4050 as listed. U5 on the bridge card must be **LS**, for its input hysteresis.
- **GALs:** program before fitting. Which `.jed` goes in which socket is in [gal/README.md](gal/README.md).
- **Sockets:** listed separately for each board. Use turned-pin sockets for the GALs, since you may reprogram them.
- **Card guides:** nothing on the Eurocards holds them except the DIN connector. Use a 3U subrack or card guides (see `docs/rev2-architecture.md`, "Mechanics").

---

## 1. Backplane (`hardware/backplane`), option 1

4-layer board. Model I edge in, Expansion Interface out, 5 ECB slots.

**ICs**

| Ref | Qty | Part | Notes |
|---|---|---|---|
| U1, U2 | 2 | 74HCT244 | Address buffers |
| U3 | 1 | ATF16V8B-15PU | GAL, program with `ecb_bridge.jed` |
| U4 | 1 | 74HC07 | Open-collector WAIT\*/INT\* driver to the Model I |

**Passives**

| Ref | Qty | Part | Notes |
|---|---|---|---|
| C1 | 1 | 470 µF 10 V electrolytic, 10 mm dia, 5 mm pitch | Supply bulk |
| C2–C10 | 9 | 100 nF ceramic | Decoupling, one per slot and IC |
| C11–C15 | 5 | 10 µF 10 V electrolytic, 5 mm dia, 2 mm pitch | Bulk at each slot |
| R1 | 1 | 470 Ω | PWR LED |
| R2 | 1 | 4.7 kΩ | EXTMEM\* (c10) pull-up |
| R3, R4 | 2 | 4.7 kΩ | Optional Model I WAIT\*/INT\* pull-ups: leave out if the Model I may run with the backplane off |
| RN1 | 1 | 4.7 kΩ × 8, SIP-9 bussed | ECB pull-ups |
| RN2 | 1 | 10 kΩ × 4, SIP-5 bussed | A20–A23 pull-downs |
| F1 | 1 | Bourns MF-RHT300 polyfuse (3 A hold) | |
| D1 | 1 | LED, 5 mm | PWR |

**Connectors and jumpers**

| Ref | Qty | Part | Notes |
|---|---|---|---|
| J1 | — | PCB edge fingers | No part: the Model I ribbon's card-edge socket plugs on here |
| J2 | 1 | 2 × 20 IDC box header, 2.54 mm, vertical | To the Expansion Interface |
| J3 | 1 | DC barrel jack, horizontal, 2.1 mm | 5 V regulated, centre positive |
| J4 | 1 | Phoenix MKDS 1,5/2-5,08 terminal block (2-way, 5.08 mm) | Alternative 5 V input; fit J3 or J4 |
| J11–J15 | 5 | DIN 41612 type C, 3 × 32 (96-pin), **female**, vertical, THT | ECB slots |
| JP1–JP5 | 5 | 2 × 2 pin header, 2.54 mm | Daisy-chain links, one per slot |
| JP6 | 1 | 1 × 2 pin header | Power switch or link |
| JP7 | 1 | 1 × 2 pin header | Model I pin 40 +5 V link, normally open |
| JP8, JP9 | 2 | 1 × 3 pin header | EI RD\*/WR\* source |

**Sockets and extras**

| Qty | Part | For |
|---|---|---|
| 1 | DIP-20 socket, 0.3" | U3 |
| up to 14 | Jumper shunts, 2.54 mm | JP1–JP5 (2 each, on empty slots), JP6, JP8, JP9 |
| 1 | 40-way ribbon with a 2 × 20 card-edge socket at each end (0.1" pitch) | Model I expansion edge to J1 |
| 1 | 5 V regulated supply, 3 A or more | J3 or J4 |

---

## 2. Bridge card (`hardware/card-bridge`), option 2

2-layer, 100 × 160 mm Eurocard for a standard ECB backplane.

**ICs**

| Ref | Qty | Part | Notes |
|---|---|---|---|
| U1, U2 | 2 | 74HCT244 | Address buffers |
| U3 | 1 | ATF16V8B-15PU | GAL, program with `ecb_bridge_card.jed` |
| U4 | 1 | 74HC07 | Open-drain WAIT\*/INT\* driver to the Model I |
| U5 | 1 | **74LS244** | Strobe receiver; must be LS |
| U6 | 1 | ATF22V10C-15PU (0.3" DIP-24) | GAL, program with `ecb_bridge_claim.jed` |
| U7 | 1 | 74HCT245 | Data buffer |

**Passives**

| Ref | Qty | Part | Notes |
|---|---|---|---|
| C1 | 1 | 47 µF 10 V electrolytic, 6.3 mm dia, 2.5 mm pitch | Bulk |
| C2–C8 | 7 | 100 nF ceramic | Decoupling |
| R1, R2 | 2 | 4.7 kΩ | Optional Model I INT\*/WAIT\* pull-ups: leave out if the Model I may run with the ECB system off |
| R3 | 1 | 1 kΩ | PWR LED |
| R4 | 1 | 10 kΩ | SYSRES\* pull-down |
| R5–R12 | 8 | 33 Ω | Data line series resistors |
| RN1 | 1 | 4.7 kΩ × 10, SIP-11 bussed | ECB pull-ups |
| RN2 | 1 | 10 kΩ × 4, SIP-5 bussed | A20–A23 pull-downs |
| D1 | 1 | LED, 3 mm, red | PWR |

**Connectors and jumpers**

| Ref | Qty | Part | Notes |
|---|---|---|---|
| J1 | 1 | DIN 41612 type C, 3 × 32 (96-pin), **male**, right-angle, THT | ECB plug |
| J2 | 1 | 2 × 20 IDC box header, 2.54 mm, **right-angle** | Model I ribbon |
| JP1 | 1 | 1 × 2 pin header | Model I pin 40 +5 V link, normally open |

**Sockets and extras**

| Qty | Part | For |
|---|---|---|
| 1 | DIP-20 socket, 0.3" | U3 |
| 1 | DIP-24 socket, **0.3"** (narrow) | U6 |
| 1 | Jumper shunt (only if JP1 is used) | JP1 |
| 1 | 40-way ribbon, 2 × 20 card-edge socket (Model I end) to 2 × 20 IDC socket (card end), pin n = pin n | Model I to J2 |
| 1 | Standard ECB backplane (e.g. RetroBrew) and its 5 V supply | |

---

## 3. FPGA card (`hardware/card-fpga`)

Tang Nano 20K, IDT7132 dual-port RAM, graphics and Am9511 emulation.

**ICs and modules**

| Ref | Qty | Part | Notes |
|---|---|---|---|
| U1 | 1 | IDT7132SA or 7132LA, 2K × 8 dual-port RAM, 48-pin 0.6" DIP | |
| U2 | 1 | 74HCT245 | RAM ↔ ECB data |
| U3 | 1 | 74HCT245 | Port ↔ ECB data |
| U4 | 1 | ATF22V10C-15PU (0.3" DIP-24) | GAL, program with `ecb_mem_decode.jed` |
| U5 | 1 | ATF16V8B-15PU | GAL, program with `ecb_io_decode.jed` |
| U6 | 1 | CD74HC4050E | 5 V → 3.3 V level shifter |
| U7 | 1 | Sipeed Tang Nano 20K | Load the bitstream from `fpga/` (see `fpga/build20k.tcl`) |
| Q1–Q10 | 10 | 2N7000, TO-92 | 3.3 V ↔ 5 V level shifting |

**Passives and LEDs**

| Ref | Qty | Part | Notes |
|---|---|---|---|
| C1–C6 | 6 | 100 nF ceramic | Decoupling |
| C7 | 1 | 100 µF 10 V electrolytic, 6.3 mm dia, 2.5 mm pitch | Bulk |
| C8 | 1 | 10 µF 10 V electrolytic, 6.3 mm dia, 2.5 mm pitch | |
| R1, R2, R5–R9 | 7 | 10 kΩ | |
| R3, R4 | 2 | 4.7 kΩ | |
| R10 | 1 | 470 Ω | LED |
| R11 | 1 | 1 kΩ | LED |
| RN1 | 1 | 4.7 kΩ × 8, SIP-9 bussed | FD pull-ups to 3.3 V |
| RN2 | 1 | 4.7 kΩ × 8, SIP-9 bussed | XD pull-ups to 5 V |
| D2 | 1 | 1N5819 Schottky | Tang Nano 5 V feed |
| D3 | 1 | BAT85 Schottky | |
| D4 | 1 | LED, 3 mm, green | ACT |
| D5 | 1 | LED, 3 mm, red | PWR |

**Connectors and jumpers**

| Ref | Qty | Part | Notes |
|---|---|---|---|
| J1 | 1 | DIN 41612 type C, 3 × 32, male, right-angle, THT | ECB plug |
| JP1 | 1 | 1 × 2 pin header | BUSY → WAIT (recommended on) |
| JP2 | 1 | 1 × 2 pin header | Interrupt enable |
| JP3 | 1 | 1 × 2 pin header | FULL 2K: only with no Expansion Interface, and **never** with the bridge card |
| JP4 | 1 | 1 × 2 pin header | Port block 50h → 70h |

**Sockets and extras**

| Qty | Part | For |
|---|---|---|
| 1 | DIP-48 socket, 0.6" | U1 |
| 1 | DIP-24 socket, **0.3"** (narrow) | U4 |
| 1 | DIP-20 socket, 0.3" | U5 |
| 2 | 1 × 20 female header, 2.54 mm | Tang Nano 20K socket. Rows 20.32 mm apart: measure your module before soldering |
| 4 | Jumper shunts | JP1–JP4 |

---

## 4. SD card (`hardware/card-sd`)

Raspberry Pi Pico, FreHD-compatible on ports C0h–CFh.

**ICs and modules**

| Ref | Qty | Part | Notes |
|---|---|---|---|
| U1 | 1 | 74HCT245 | ECB ↔ card data |
| U2 | 1 | ATF16V8B-15PU | GAL, program with `ecb_sd_decode.jed` |
| U3, U4 | 2 | CD74HC4050E | 5 V → 3.3 V level shifters |
| U5 | 1 | Raspberry Pi Pico (RP2040) | Load `firmware/sdcard/build/frehd_pico.uf2` |
| U6 | 1 | DS1307, DIP-8 | Real-time clock |
| Q1–Q8 | 8 | 2N7000, TO-92 | 3.3 V ↔ 5 V level shifting |
| — | 1 | Adafruit #254 microSD breakout (or any SPI microSD module wired in the same pin order) | Plugs into J2, lying flat with a straight header pointing down |

**Passives and LEDs**

| Ref | Qty | Part | Notes |
|---|---|---|---|
| C1–C5 | 5 | 100 nF ceramic | Decoupling |
| C6, C7 | 2 | 10 µF 10 V electrolytic, 5 mm dia, 2 mm pitch | |
| R1, R2 | 2 | 4.7 kΩ | |
| R3 | 1 | 330 Ω | LED |
| R4 | 1 | 1 kΩ | LED |
| R5–R7 | 3 | 10 kΩ | ACK and card-detect pull-ups (R7 sits under the SD module: keep it flat) |
| RN1 | 1 | 4.7 kΩ × 8, SIP-9 bussed | PD pull-ups to 3.3 V |
| RN2 | 1 | 4.7 kΩ × 8, SIP-9 bussed | XD pull-ups to 5 V |
| D1 | 1 | 1N5819 Schottky | Pico VSYS feed |
| D2 | 1 | LED, 3 mm, green | ACT |
| D3 | 1 | LED, 3 mm, red | PWR |
| Y1 | 1 | 32.768 kHz watch crystal, 12.5 pF, 2 × 6 mm cylinder | Mount flat (it sits under the SD module) |
| BT1 | 1 | Keystone 103 CR2032 holder, plus a CR2032 cell | RTC backup |

**Connectors and jumpers**

| Ref | Qty | Part | Notes |
|---|---|---|---|
| J1 | 1 | DIN 41612 type C, 3 × 32, male, right-angle, THT | ECB plug |
| J2 | 1 | 1 × 8 female header, 2.54 mm | SD module |
| J3 | 1 | 1 × 4 pin header | Spare Pico GPIO (3.3 V only) |
| JP1 | 1 | 1 × 2 pin header | Card enable |

**Sockets and extras**

| Qty | Part | For |
|---|---|---|
| 1 | DIP-20 socket, 0.3" | U2 |
| 1 | DIP-8 socket, 0.3" (optional) | U6 |
| 2 | 1 × 20 female header, 2.54 mm | Pico socket |
| 2 | 1 × 20 male header, 2.54 mm | Soldered to the Pico, if it came without |
| 1 | Jumper shunt | JP1 |
| 1 | microSD card, FAT32 | |

---

## 5. Banked memory card (`hardware/card-xmem`)

512 KB, X-MEM/80 and SuperMem compatible, at 8000h–FFFFh.

**ICs**

| Ref | Qty | Part | Notes |
|---|---|---|---|
| U1 | 1 | Alliance AS6C4008-55PCN, 512K × 8 SRAM, 32-pin 0.6" DIP | |
| U2 | 1 | 74HCT245 | ECB ↔ RAM data |
| U3 | 1 | ATF16V8B-15PU | GAL, program with `ecb_xmem_io.jed` |
| U4 | 1 | ATF16V8B-15PU | GAL, program with `ecb_xmem_mem.jed` |
| U5, U6 | 2 | 74HCT273 | Low and high page registers |
| U7 | 1 | 74HCT157 | Page multiplexer |
| U8 | 1 | 74HCT244 | Page register readback |

**Passives and LEDs**

| Ref | Qty | Part | Notes |
|---|---|---|---|
| C1–C8 | 8 | 100 nF ceramic | Decoupling |
| C9 | 1 | 10 µF 10 V electrolytic, 5 mm dia, 2 mm pitch | Bulk |
| R1, R2 | 2 | 10 kΩ | Jumper pull-ups |
| R3 | 1 | 1 kΩ | LED |
| D1 | 1 | LED, 3 mm, red | PWR |

**Connectors and jumpers**

| Ref | Qty | Part | Notes |
|---|---|---|---|
| J1 | 1 | DIN 41612 type C, 3 × 32, male, right-angle, THT | ECB plug |
| JP1 | 1 | 1 × 2 pin header | Fitted: SuperMem mode (32K pages, OUT 43h). Open: X-MEM mode (16K pages, OUT 41h/42h) |
| JP2 | 1 | 1 × 2 pin header | Card enable |

**Sockets and extras**

| Qty | Part | For |
|---|---|---|
| 1 | DIP-32 socket, 0.6" | U1 |
| 2 | DIP-20 socket, 0.3" | U3, U4 |
| 2 | Jumper shunts | JP1, JP2 |

With the backplane, set JP8/JP9 to 2-3 when this card is fitted (see the backplane notes).

---

## Totals for a complete system

A system is the three daughter cards plus **either** the backplane **or** the bridge card. Add the columns you need. These are the parts used on several boards, and the ones easiest to get wrong when ordering:

| Part | FPGA | SD | Banked mem. | + Backplane | + Bridge |
|---|---|---|---|---|---|
| DIN 41612 C96 male right-angle | 1 | 1 | 1 | — | 1 |
| DIN 41612 C96 female vertical | — | — | — | 5 | — |
| ATF16V8B-15PU | 1 | 1 | 2 | 1 | 1 |
| ATF22V10C-15PU (0.3") | 1 | — | — | — | 1 |
| 74HCT245 | 2 | 1 | 1 | — | 1 |
| 74HCT244 | — | — | 1 | 2 | 2 |
| 74HC07 | — | — | — | 1 | 1 |
| CD74HC4050E | 1 | 2 | — | — | — |
| 2N7000 | 10 | 8 | — | — | — |
| 100 nF ceramic | 6 | 5 | 8 | 9 | 7 |
