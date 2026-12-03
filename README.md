# Artemis Watch 2.0: teardown, rebuild and reprogram

![Status: done](https://img.shields.io/badge/status-done-brightgreen)
![MCU: ESP32-S3](https://img.shields.io/badge/MCU-ESP32--S3--MINI--1-blue)
![Next: ZSWatch](https://img.shields.io/badge/next-ZSWatch-lightgrey)

I bought CircuitMess's NASA-themed Artemis Watch 2.0, took it down to its parts, put it back together, and changed its software to my liking. It is the prelude to my ZSWatch project.

[Timeline](docs/timeline.md) · [Thought process](docs/thought-process.md) · [Teardown and rebuild](docs/teardown-and-rebuild.md) · [Hardware](docs/hardware.md) · [Software](docs/software.md) · [Sources](docs/sources.md)

| Before: running, 14:41 | After: rebuilt and booting, 15:08 |
|---|---|
| ![Green watch face running](media/2026-10-05_144127_running-green-face.jpg) | ![ARTEMIS on screen after the rebuild](media/2026-10-05_150859_boots-artemis.jpg) |

## Table of contents

- [About](#about)
- [How to read this repository](#how-to-read-this-repository)
- [The project at a glance](#the-project-at-a-glance)
- [Hardware](#hardware)
- [Software](#software)
- [What this build shows](#what-this-build-shows)
- [Open questions](#open-questions)
- [Repository layout](#repository-layout)
- [Acknowledgments](#acknowledgments)
- [License](#license)

## About

The Artemis Watch 2.0 is sold as a programmable watch for learning to code. Press coverage from its April 2026 launch describes an ESP32-S3 device with an accelerometer, gyroscope, buzzer and open firmware. I described it as a watch I needed to put together (**Told**), while CircuitMess's help center says it arrives fully assembled (**Source**). What the photos document is a working watch taken fully apart and rebuilt (**Photo**).

## How to read this repository

Each claim in the docs carries a tag, so you can tell evidence from reconstruction.

| Tag | Meaning |
|---|---|
| **Told** | From my own description of the project |
| **Photo** | Visible in a photo in [`media/`](media/README.md) |
| **Source** | From a page listed in [`docs/sources.md`](docs/sources.md) |
| **Inferred** | A reasonable reading of the evidence that I have not confirmed |

Times come from photo filenames. The photos carry no other date information.

## The project at a glance

| Step | When | Evidence |
|---|---|---|
| Watch running before teardown | 2026-10-05 14:41 | Photo |
| Case open | 14:52 | Photo |
| Fully apart, parts laid out | 14:59 | Photo |
| Display and battery reconnected | 15:02 to 15:03 | Photo |
| First power-up: low battery warning | 15:03 | Photo |
| Case closed | 15:05 | Photo |
| Boots on USB power | 15:08 | Photo |

Start to finish: about 27 minutes.

![All parts laid out](media/2026-10-05_145946_all-parts.jpg)

## Hardware

| Part | Marking seen | Tag |
|---|---|---|
| Main module | ESP32-S3-MINI-1, MCN4R2 | Photo |
| Real-time clock | PCF8563 | Photo |
| Battery | NST 403048, 3.7 V, 600 mAh, 2.22 Wh | Photo |
| Main PCB | V0.9 | Photo |
| Back art panel | V0.5 | Photo |
| Inputs | Edge scroll wheel and a side button | Photo |
| Port | USB-C | Photo |

Full notes, including where sources disagree, are in [docs/hardware.md](docs/hardware.md).

## Software

I changed the software at three levels (**Told**):

1. **Built-in themes and settings** on the watch.
2. **CircuitBlocks programs** written in the browser.
3. **A custom firmware build** of the CircuitMess code.

My program and firmware files are not in this repository yet. [docs/software.md](docs/software.md) explains each route, how to flash, and how to get back to stock.

## What this build shows

- The whole watch is four layers: art panel, battery, PCB, display. (**Photo**)
- The display connects through one flat flex and the battery through one two-pin plug. Those are the only two connections to undo. (**Photo**)
- A freshly reconnected battery can be too low to run the watch. That warning is not a failed rebuild; USB power brought it back. (**Photo**)

## Open questions

These need my own notes or files:

- [ ] Which of the photographed screens are stock and which are mine?
- [ ] Add my CircuitBlocks projects.
- [ ] Add my firmware changes, or a link to the fork.
- [ ] Purchase date and price paid.
- [ ] Why the watch showed Sep 26 in a photo named Oct 5.

## Repository layout

```text
artemis-watch-2.0/
├── README.md
├── docs/
│   ├── timeline.md
│   ├── thought-process.md
│   ├── teardown-and-rebuild.md
│   ├── hardware.md
│   ├── software.md
│   └── sources.md
├── firmware/      (place for my own code)
└── media/         (24 photos, indexed)
```

## Acknowledgments

- **CircuitMess** and **Geek Club**, whose marks are on the watch, for the hardware.
- The contributors to [GC_Artemis-Firmware](https://github.com/CircuitMess/GC_Artemis-Firmware).

This is a personal project log. It is not affiliated with CircuitMess, Geek Club or NASA.

## License

No license chosen yet. The upstream firmware page showed no license either, so check with CircuitMess before redistributing modified firmware.
