# Thought process

What I was trying to do and why. Anything marked **Inferred** is reconstructed from the order of the photos and should be confirmed or rewritten.

## Why this watch first

I treated the Artemis Watch 2.0 as a prelude to the ZSWatch (**Told**). It offers the same ideas in a gentler form: a microcontroller, a small display, motion sensing, a battery, and firmware you can rebuild. If something went wrong, the maker offers a restore button. (**Source**)

## Decisions, in order

### 1. Record it working before touching it

The first three photos show the watch powered, a second screen, and the closed back. Everything after that is the teardown. (**Photo**) That gives a "known good" reference to compare against after the rebuild. (**Inferred**)

### 2. Take it down to single parts

I did not stop at opening the case. The display, art panel, battery and PCB each got their own photo, then one group photo. (**Photo**) The aim looks like understanding the stack order and the connections. (**Inferred**)

### 3. Test before closing

The battery and display were reconnected outside the case, and the watch was powered at 15:03, before it was closed. (**Photo**) That order catches a badly seated flex while it is still easy to reach. (**Inferred**)

### 4. Read the low battery warning correctly

The watch showed "Low battery! Shutting down." A lit display with readable text meant the display, flex and main chip were working, and only charge was missing. I carried on with assembly and confirmed it on USB power. (**Photo** for the events, **Inferred** for the reasoning)

### 5. Then go into software

I worked at three levels: on-watch themes and settings, CircuitBlocks programs, and a custom firmware build. (**Told**) The order I did them in is not recorded.

## What carried over to the ZSWatch

| Lesson here | Where it shows up next |
|---|---|
| Know the stack height and order | Case CAD and fit for the ZSWatch |
| Reconnect and test outside the case | Bench photos of boards and screens running loose |
| Battery behavior is part of the build | Several cells compared on the ZSWatch bench |

The connections in this table are **Inferred**.

## Still to write in my own words

- What made me choose this watch?
- What did I want the software to do that stock did not?
- What was hardest, and what would I do differently?
