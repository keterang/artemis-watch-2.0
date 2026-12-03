# Teardown and rebuild

Every step below follows the photos from 2026-10-05.

> [!CAUTION]
> Unplug USB before opening the case. Do not bend, pry or puncture the battery pouch.

## Tools

A small screwdriver for the three case screws. The exact size is not recorded.

## Teardown

### 1. Remove the three case screws

Two sit at the display end and one at the USB end.

![Back of the case](../media/2026-10-05_144242_back-case-closed.jpg)

### 2. Open the case

The battery sits in the back half, under the PCB. It stays tethered by its red and black leads.

![Case opened](../media/2026-10-05_145248_case-opened.jpg)

### 3. Free the display

It lifts off the PCB but stays attached by a flat flex. Release the connector latch before pulling the flex.

![Display lifted](../media/2026-10-05_145422_display-lifted.jpg)

### 4. Take out the panel and battery

| Panel, art side | Panel, NO STEP side | Battery |
|---|---|---|
| ![](../media/2026-10-05_145450_art-panel-front.jpg) | ![](../media/2026-10-05_145458_art-panel-no-step.jpg) | ![](../media/2026-10-05_145826_battery-600mah.jpg) |

### 5. Fully apart

| PCB | Display back and screws | Case halves |
|---|---|---|
| ![](../media/2026-10-05_145832_main-pcb.jpg) | ![](../media/2026-10-05_145854_display-back-and-screws.jpg) | ![](../media/2026-10-05_145903_clear-case-halves.jpg) |

![Everything laid out](../media/2026-10-05_145946_all-parts.jpg)

## Rebuild

### 1. Seat the display flex

![Seating the flex](../media/2026-10-05_150225_seating-display-flex.jpg)

### 2. Connect the battery

The plug and socket are keyed. Line them up before pressing.

| Lined up | Connected |
|---|---|
| ![](../media/2026-10-05_150248_battery-plug-aligned.jpg) | ![](../media/2026-10-05_150303_battery-plugged.jpg) |

### 3. Test before closing

Mine came up with a low battery warning and shut down.

| Text first | Then the icon |
|---|---|
| ![](../media/2026-10-05_150314_low-battery-text.jpg) | ![](../media/2026-10-05_150321_low-battery-icon.jpg) |

### 4. Restack

Panel, then battery, then PCB, then display.

| Panel going in | Panel seated | Stack |
|---|---|---|
| ![](../media/2026-10-05_150347_panel-into-case.jpg) | ![](../media/2026-10-05_150353_panel-seated.jpg) | ![](../media/2026-10-05_150424_stack-battery-pcb-display.jpg) |

### 5. Close and screw down

Check that no battery lead is pinched between the halves.

| Closing | Closed |
|---|---|
| ![](../media/2026-10-05_150500_closing-case.jpg) | ![](../media/2026-10-05_150544_closed-side-view.jpg) |

### 6. Confirm on USB power

![Boots to ARTEMIS](../media/2026-10-05_150859_boots-artemis.jpg)

## If it does not come back

| Symptom | Try |
|---|---|
| Nothing on screen | Reseat the display flex; check the latch is closed |
| Low battery warning | Charge over USB, then try again |
| White screen or freeze after coding | Restore the firmware, see [software.md](software.md#back-to-stock) |
