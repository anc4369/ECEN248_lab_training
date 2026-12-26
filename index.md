---
title: Home
---

# ECEN248 Lab Training

Hands-on training for ECEN248 TAs and peer teachers. It focuses on the lab equipment and software rather than specific labs, and on recognizing common student bugs.

**Starter files:** [248NeededFiles.zip](files/248NeededFiles.zip)

**Before training:** review the [ECEN248 Lab Troubleshooting](https://anc4369.github.io/ECEN248_lab_troubleshooting/) site.

## Contents

1. [Before You Start](#before-you-start)
2. [Breadboarding Equipment](#breadboarding-equipment)
3. [Breadboard Practice (Lab 2)](#breadboard-practice-lab-2)
4. [Lab Computer Setup](#lab-computer-setup)
5. [Vivado Projects](#vivado-projects)
6. [Lab 8 Part 1: Clock Divider](#lab-8-part-1-clock-divider)
7. [Oscilloscope and Logic Analyzer](#oscilloscope-and-logic-analyzer)
8. [Lab 8 Part 2: Hierarchical Design](#lab-8-part-2-hierarchical-design)
9. [Debugging Scenarios](#debugging-scenarios)

---

## Before You Start

### What This Training Assumes
<!-- TODO: basic breadboarding and Verilog knowledge -->
*Content coming soon.*

### Checking Out an ECEN248 Lab Kit
<!-- TODO: how to check out lab equipment in Common Labs when completing the training independently; instructors should secure kits or show TAs/PTs how to check them out -->
*Content coming soon.*

[↑ Back to contents](#contents)

---

## Breadboarding Equipment

### DC Power Supply

All breadboarding labs will use the DC power supply to supply power to breadboards.

<p align='center'><img src='images/DC-power-supply.png' width='66%'></p>

1. Turn on the **power supply**.
2. Set **channel 1** to **5V, 0.1A**. These are the settings for all breadboaridng labs.
    - Use the numbered softkeys to switch between channels.
    - Type the value and press `enter` to update the value.
    - To supply power to the ports, press `on` above the corresponding channel. *Wait to do this until after the breadboard is setup.*
3. Connect the leads to the red and black port for **channel 1**

> Debugging Tip: **Recognizing Shorts.** The screen reads what the power supply is actually providing. If the voltage is much lower than what was set (i.e. Supply is set to 5V but is reading ~1V), this usually indicated a **short from VDD to GND**. *Always turn off the channel before debugging the circuit and watch out for hot components*. 

### Multimeter

All breadboarding labs will use the multimeter to measure DC voltages on the breadboards.

<p align='center'><img src='images/multimeter.png' width='66%'></p>

- Turn on the **multimeter**
- make sure `DCV` is selected if not already
- Connect the red and black leads to the top right and middle right ports. If a student is not reading any voltage, check to make sure they connected to the correct ports.

> Debugging Tip: The multimeter automatically adjusts units between **mV** and **V**; Students sometimes will see ~50 *mV* and misinterpret this as 50 V and mark it as a high signal.

[↑ Back to contents](#contents)

---

## Breadboard Practice (Lab 2)

### Boolean Expressions to Build

Implement the following logic expressions from lab 2 on the breadboard.

#### Logic Expressions
```
P0 = I + H + CS
P1 = H xor S + CI
P2 = (IC)' + HS
```

Follow the general layout below when placing ICs on the breadboard. This is what the students will be directed to use in the manuals to make it easier for TAs/PTs to help and check each student.

<p align='center'><img src='images/suggested-breadboard-layout-lab2.png' width='45%'><img src='images/annotated-breadboard.png' width='43%'></p>

1. Connect Power Supply to breadboard
    - **VDD**: Connect the **red lead** of the **power supply** to the **top red power rail** on the breadboard.
    - **GND**: Connect the **black lead** of the **power supply** to the **top blue power rail** on the breadboard.
> **Debugging TIP**: Students often miss that power rails (continuous red/blue lines) are isolated from eachother. In order to use other power rails on the board, you must use wires to connect them. 

2. Check Power Supply with Multimeter
    - Connect the **black lead** of the **multimeter** to **GND**. Make sure students know that this will always stay at **GND** when measuring voltage.
    - Connect the **red lead** of the **multimeter** to **VDD**. 
    - Press the yellow `on` softkey on the **power supply** to turn on *channel 1*.
    - The voltage should read close to **5 V**
    - Press the yellow `on` softkey again to turn off *channel 1*.

3. Place the ICs on the Breadboard.
    - Following the suggested layout, place the ICs on the breadboard.
    - **ALWAYS orient the IC with the notch at the top**. Make sure to emphasize this to the students--a flipped IC will cause the IC to heatup and may melt the breadboard. If this occurs, let the everything cool and notify lab staff so the breadboard and IC can be replaced. 
> **Debugging TIP**: Check the identifier on the IC matches the logic gate you are looking for; ICs are sometimes placed into the wrong bins.

4. Connect ICs to VDD and GND
    - Reference the pinout diagrams in the lab kits.
    - Use wires to extend **VDD** and **GND** to the vertical power rails next to the ICs. This is optional, but will help keep the breadboard organizaed and clean.
    - Usewires to connect the **VDD pins** on the IC to **VDD** and **GND pins** to **GND**.

5. Implement Logic Expressions--*Check as you go*
    - **inputs**: Each expression shared the same inputs. All inputs can be supplied from one row per variable following the suggested layout. This allows inputs to be toggled with a single wire connected to either **VDD** (logic '1') or **GND** (logic '0').
    - **outputs**: Each output should be connected to an LED placed according to the suggested layout. The long LED wire should connect to the output and the short wire to **GND**. When testing outputs with the multimeter, remove LEDs as they will drop the high voltages to **~0.7 V**.
    <!-- insert image of LED?-->
    - Build each logic expression (p0, p1, p2) *one at a time*. Make sure to use the **multimeter** to check each gate and expression **as you build**. Don't forget to turn on *channel 1* before checking voltages.  

> **Debugging TIP**: **Check for VDD and GND.** Use the **multimeter** to check the **VDD** and **GND** pins of each IC. 

> **Debugging TIP**: **Check LEDs.** If an LED is not lighting up when it is supposed to, first double check that it was oriented correctly. If it still does not light up, remove the LED and check the output with a **multimeter**. If the multimeter reads high, then the LED was likely broken.

> **Debugging TIP**: **Check and Replace ICs.** It is possible that ICs can be damaged from previous lab sections. When you are tracing logic, if you come across a gate that is not behaving as expected after checking your wiring, you may take it to the **Equipment Checkout** to exchange it for a new one. 

6. Check the Final Circuit
    - Using the partially complete truth table, check that your circuit behaves as expected. For lab 2, students will fill out the missing rows on their own.
    - Emphasize to students that this should NOT be their first time checking the circuit, but they should instead check and ask questions as they build.

[↑ Back to contents](#contents)

---

## Lab Computer Setup

### Signing In to the Lab Computers
<!-- TODO: log into the Linux machines -->
*Content coming soon.*

### Setting Up Your Home Directory
<!-- TODO: link to Engineering Helpdesk "Home-Directory Setup" page -->
*Content coming soon.*

### Accessing Your Files From Home
<!-- TODO: Olympus / home directory as a network drive -->
*Content coming soon.*

### Getting the Starter Files
Download the starter files: **[248NeededFiles.zip](files/248NeededFiles.zip)**

<!-- TODO: unzip into the ECEN248 folder; copy testbenches into a project like the lab manual asks:
cd <project_folder>
cp <testbench_file> . -->
*Content coming soon.*

[↑ Back to contents](#contents)

---

## Vivado Projects

### Starting Vivado and Creating a Project
<!-- TODO: start Vivado, new project, add design sources / testbenches / XDC -->
*Content coming soon.*

### Vivado Freezes When Choosing a Project Location
<!-- TODO: clicking the three dots freezes Vivado. Fix: kill Vivado and restart; type the folder location instead. List other freezing scenarios. -->
*Content coming soon.*

[↑ Back to contents](#contents)

---

## Lab 8 Part 1: Clock Divider

### Overview
<!-- TODO: practice RTL coding and synthesis with the Lab 8 clock divider -->
*Content coming soon.*

<p align='center'><img src='images/ECEN248_lab8_overview.png' width='66%'></p>

### Programming the Zybo Board
*Content coming soon.*

### Measuring the Output
<!-- TODO: with the board programmed, use the logic analyzer to finish part 1 (see Oscilloscope and Logic Analyzer section) -->
*Content coming soon.*

[↑ Back to contents](#contents)

---

## Oscilloscope and Logic Analyzer

### Connecting the Logic Analyzer Cables
*Content coming soon.*

<p align='center'><img src='images/LogicAnalyzerCables.jpeg' width='66%'></p>

### Controls
<!-- TODO: horizontal knob, Default Setup, Digital key, far-right knobs, Cursors key and knob -->
*Content coming soon.*

<p align='center'><img src='images/LogicAnalyzerControls.jpeg' width='66%'></p>

### Oscilloscopes Without a Touchscreen
<!-- TODO: softkeys, Entry knob, Back button, cursor mode, turning one digital channel on/off -->
*Content coming soon.*

[↑ Back to contents](#contents)

---

## Lab 8 Part 2: Hierarchical Design

### Overview
<!-- TODO: hierarchical design and Zybo board programming -->
*Content coming soon.*

<p align='center'><img src='images/lab8_toplevel_schematic.png' width='66%'></p>

### Common Mistakes
<!-- TODO: module names, port definitions, what is set as top, XDC typos. Start from the part 1 XDC and change the names instead of writing a new one. -->
*Content coming soon.*

[↑ Back to contents](#contents)

---

## Debugging Scenarios

These exercises cause common student bugs on purpose so you can recognize them in lab.

### Vivado Freezes
*Content coming soon.*

### Module Name Does Not Match the Testbench
*Content coming soon.*

### Design Source Set as Top During Simulation
*Content coming soon.*

### Wrong Testbench Set as Top
*Content coming soon.*

### Testbench Set as Top During Synthesis
*Content coming soon.*

### Port Bit Width Mismatch With the XDC
*Content coming soon.*

### .Xil Input/Output Error or Synthesis Stuck Queuing
See the [troubleshooting site](https://anc4369.github.io/ECEN248_lab_troubleshooting/Bitstream_Fails_to_Generate.html), Bitstream Fails to Generate, item C.

*Content coming soon.*

[↑ Back to contents](#contents)
