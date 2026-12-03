# Software

I changed the watch at three levels (**Told**). My own files still need to be added under [`firmware/`](../firmware/README.md). The steps here come from CircuitMess's help center and firmware README (**Source**).

| Level | Tool | Risk | Undo |
|---|---|---|---|
| 1. Themes and settings | The watch | None | Change it back |
| 2. CircuitBlocks | Browser | Low | Restore firmware |
| 3. Custom firmware | ESP-IDF | Medium | Restore firmware or esptool |

## Screens in the photos

| Green face | Orange screen | ARTEMIS |
|---|---|---|
| ![](../media/2026-10-05_144127_running-green-face.jpg) | ![](../media/2026-10-05_144217_motion-screen-orange.jpg) | ![](../media/2026-10-05_150859_boots-artemis.jpg) |

- The green face shows battery, time, date and a LOADING bar over a background of instrument names such as MASTCAM-Z, RIMFAX and MOXIE, which are Perseverance rover instruments.
- The orange screen looks like a level or motion display. (**Inferred**)
- Which of these are stock and which are mine is not recorded.

## Level 1: themes and settings

Done on the watch itself. CircuitMess says there is no app store, theme installer or watchface gallery. New faces have to be programmed.

## Level 2: CircuitBlocks

1. On a desktop, open [code.circuitmess.com](https://code.circuitmess.com) in Chrome, Edge, Opera or a current Firefox. Safari, phones and tablets do not work for this.
2. Connect the watch with a USB data cable.
3. Build the program from blocks. CircuitBlocks writes MicroPython underneath.
4. Press Run. The program is saved to the watch and restarts after a power cycle.

Things to know:

- The watch keeps only the last program run. Your sketches stay in your CircuitBlocks account.
- Your program replaces the stock software while it runs. It does not appear next to the stock apps.

## Level 3: custom firmware

Upstream: [CircuitMess/GC_Artemis-Firmware](https://github.com/CircuitMess/GC_Artemis-Firmware), in C++, forked from CircuitMess's Clockstar firmware.

The README builds with ESP-IDF 5.1 (commit `3a45d4e`) plus patches kept in that repository. Follow it for the setup, then:

```text
idf.py build
idf.py -p <PORT> flash
```

Check these first:

- **Hardware revision.** Release v2.0 adds support for hardware revision v2.0, and v2.1 and v2.1.1 deal with new displays. Use a version that matches your board. My PCB is marked V0.9, which may be a different numbering.
- **License.** The repository page showed none.

### Releases seen

| Version | Notes |
|---|---|
| v2.2 | New Bluetooth functionality |
| v2.1.1 | Fix for rotated driver parameters on new displays |
| v2.1 | Support for new displays |
| v2.0 | Support for hardware revision v2.0, minor fixes |
| v1.4 | Fix for an unresponsive white display after wakeup |
| v1.3 | Voltage calibration, motion sensor interrupt test, fix for immediate battery shutdown |
| v1.1 | Fix for battery level never reaching 100% |
| v1.0 | Production release |

## Back to stock

In CircuitBlocks: log in, connect the watch, and click **Restore Firmware**. This wipes custom code.

Or flash the release binary by hand:

```text
esptool -c esp32s3 -b 921600 -p <PORT> write_flash 0 Artemis-Firmware.bin
```

If the restore fails with an MD5 mismatch, CircuitMess suggests a different data cable, plugging directly into the computer, and trying again in a supported browser.

## Phone pairing

Charge fully first. The watch appears as "Artemis Watch".

- **iPhone:** pair from Settings, Bluetooth. No app needed.
- **Android:** pairing connects the devices, but notifications need something on the phone that speaks the watch's protocol. CircuitMess asks Android users to contact support.
