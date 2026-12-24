# C64c-switchless-kernal-select
<img src="images/module-core-parts-assembled.jpg" width="700">

## Overview
This is an implementation of the "Switchless JiffyDOS" circuit demonstrated by [Pasi Lassila](https://pasilassila.blogspot.com/2014/06/switchless-jiffydos-for-c64-short-board.html) and [The Commodore Room](https://www.youtube.com/watch?v=80K6jE_3pM4).  The module allows a Commodore 64C computer to choose its startup kernal, determined by checking if the `RESTORE` key is held during a system reset (power cycle).  Furthermore, the module may drive an optional RGB LED to indicate which ROM is selected by changing the LED color.

Note that the system interface for this module is that of a 27128 EPROM, which renders it directly compatible with _some_ Commodore 64C computers.  This module replaces the kernal/BASIC ROM IC 251913-01, which is typically found in the "short-board" version of the C64C.  Consequently, the module is NOT compatible with the "breadbin" C64 models as they use a different type of EPROM for the kernal ROM.  In addition, the original C64C keyboard mounting brackets will likely interfere with the installation of this module.  The following 3D model may be printed and used to address this issue: [C64c Shortboard Keyboard Brackets](https://www.thingiverse.com/thing:7438814).

This repo contains the module schematics, bill of materials, and gerber files so that you can make your own hardware.

## Operation
For the Commodore 64, both the `RESET` and `RESTORE` signals are considered active when they are in a "low" or logical 0 state.  `RESET` becomes active momentarily when the computer power-cycles, and `RESTORE` becomes active while the key is pressed.  The kernal replacement module monitors these signals and uses a flip-flop to capture and store an output state `S`:

- if `RESET` transitions from logical 0 to logical 1 (system reset complete) and `RESTORE` is simultaneously at logical 1 (key not pressed), then `S` is stored with the logical 1 state
- if `RESET` transitions from logical 0 to logical 1 (system reset complete) and `RESTORE` is simultaneously at logical 0 (key pressed), then `S` is stored with the logical 0 state
- The logical 1 to logical 0 state transition for `RESET` does not change the output state of `S`.

The value of `S` is used as the input for `A14` on the EPROM, thus selecting the lower 16KB when `S` is 0 (`RESTORE` held on power cycle) or the upper 16KB when `S` is 1.

Since the SN74HC74N flip flop simultaneously outputs both `S` and its complement `S#`, the module can leverage these signals to indicate which ROM is selected by illuminating a different color of a multicolor LED (e.g. RED when `S` is 1 and BLUE when `S#` is 1).

## Assembly and Installation
This module requires modification to the C64C system board.  At least two wires must be soldered to the board, and depending on your hardware configuration, the kernal/BASIC ROM may need to be desoldered from the system board.  I have opted to install a socket in the kernal/BASIC ROM footprint and two pin headers where wires will be connected, thus allowing for a flexible/no-soldering solution for when the module needs removal.  These steps are illustrated below and may be omitted as desired.

### ROM Selection
The ROM that is selected when the `RESTORE` key is NOT held during a power cycle must be placed in the high page of memory of the 27C256-compatible EPROM.  Please review the [Operation](#Operation) section for an overview of how the ROM bank selection signals are created.  For my installation, I prepared an EPROM with the stock 251913-01 ROM in the low/first 16KB and a version that replaces the kernal code with JiffyDOS in the high/upper 16KB.  This has the effect of using the JiffyDOS-enabled kernal on power cycle when the `RESTORE` key is not pressed.

For a tutorial on preparing a multi-kernal image and writing the image to an EPROM (as well as the theory on how these modules work), please review "[Understanding and Making a Retro-Computer Multi-ROM Switcher](https://www.youtube.com/watch?v=c0dO_dE3bmg)" (see table of contents in video).

### System Board Modifications

1. Locate U4, the C64C kernal/BASIC ROM (251913-01), and remove it from the system board.
2. Optionally install a socket in U4, if desired.
3. Locate resistor R17.  The `RESTORE` signal is obtained from the trace that is connected to the positive (+) terminal of the adjacent capacitor.  If a modular installation is desired, remove resistor R17.  Otherwise skip to __step 6__.

<img src="images/module-installation-1.jpg" width="700">

4. Solder a pin header in the hole of the `RESTORE` signal trace.

<img src="images/module-installation-2.jpg" width="700">

5. Reinstall resistor R17 as depicted or use a new resistor of the same value if the resistor leads are too small.  NOTE: I have intentionally not specified the resistor value or listed it in the [Bill of Materials](Bill%20of%20Materials.md) as the factory-installed resistor from my machine differs in value from the one listed in the schematics.

<img src="images/module-installation-3.jpg" width="700">

6. Locate the via adjacent to R3; the `RESET` signal is obtained from this via.  Vacate the via of solder.  If a modular installation is NOT desired, skip to __step 8__.

<img src="images/module-installation-4.jpg" width="700">

7. Solder a pin header in the `RESET` signal via.

<img src="images/module-installation-5.jpg" width="700">

8. Solder wires to the `RESET` and `RESTORE` signal points that are identified in previous steps (if pin headers are not installed).  Identify the `RESET` and `RESTORE` pads on the module as this the where the other ends of each signal wire connects to.

<img src="images/module-installed.jpg" width="700">

### Power LED Replacement
As noted in the [Operation](#Operation) section, the module uses the `S` and `S#` signals to drive an optional common-cathode RGB LED and replacement computer power light.  The LED outputs are located on the module PCB and are labelled `S` and `S#` for the LED color pins, and `LED-` for the LED's common pin.  Please review the Operation section to determine when these signals are active and allocate the red/green/blue colors accordingly.

A 2kΩ resistor (R2) on the module PCB limits the LED current between 1mA and 1.5mA (assuming forward voltages between 2.0V and 3.0V), and may be changed as needed.  Note that the SN74HC74N drives the LED _directly_ from the `S` and `S#` pins and thus a maximum output current of approximately 4mA is in effect (source: [datasheet](https://www.ti.com/lit/ds/symlink/sn74hc74.pdf)).

---
Shield: [![CC BY-SA 4.0][cc-by-sa-shield]][cc-by-sa]

This work is licensed under a
[Creative Commons Attribution-ShareAlike 4.0 International License][cc-by-sa].

[![CC BY-SA 4.0][cc-by-sa-image]][cc-by-sa]

[cc-by-sa]: http://creativecommons.org/licenses/by-sa/4.0/
[cc-by-sa-image]: https://licensebuttons.net/l/by-sa/4.0/88x31.png
[cc-by-sa-shield]: https://img.shields.io/badge/License-CC%20BY--SA%204.0-lightgrey.svg
