# Hardware

![Main PCB](../media/2026-10-05_145832_main-pcb.jpg)

## Read directly from the parts

| Part | Marking | Notes |
|---|---|---|
| Module | ESPRESSIF ESP32-S3-MINI-1, MCN4R2 | N4R2 indicates 4 MB flash and 2 MB PSRAM, which matches press coverage (**Source**) |
| Clock chip | PCF8563, 2608Y, XBLW | Real-time clock |
| Crystals | 32.768 (two) | One near the clock chip, one near the buzzer |
| Battery | NST 403048, 3.7 V, 600 mAh, 2.22 Wh, 260525w | 403048 usually encodes 4.0 x 30 x 48 mm (**Inferred**) |
| Main PCB | V0.9 on the front, 2620 on the back | |
| Art panel | V0.5 | Geek Club and CircuitMess marks, two QR codes |
| Display | No readable part number | Square visible area, flat flex |
| Buzzer | Square black part with a center hole | |
| LEDs | Several along the PCB edges | One lit orange or red in powered photos |
| Inputs | Scroll wheel at one corner, side button | |
| Ports | USB-C, two-pin battery socket | |

## Reported elsewhere, not confirmed on my unit

| Claim | Where | My check |
|---|---|---|
| Accelerometer and gyroscope | CircuitMess product page, Notebookcheck | Not identified by part number |
| Compass and temperature sensor | Notebookcheck | Not identified |
| WiFi 4 and Bluetooth 5 | CNX Software, through a search summary | Follows from the module |
| No heart rate or SpO2 sensor | Notebookcheck | None visible |

## Where sources disagree

| Topic | One says | Another says | What I do |
|---|---|---|---|
| Display size | 1.14 inch | 1.44 inch (same article, CNX Software) | Left open; not measured |
| Price | $129 at launch | $149 on the product page | Both noted; what I paid is not recorded |
| Assembly | "No assembly required" and "arrives fully assembled" | A generic product card mentions a build guide | Treated as sold assembled |
