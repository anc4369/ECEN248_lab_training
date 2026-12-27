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
This training assumes introductory breadboarding and RTL experience. 

### Checking Out an ECEN248 Lab Kit
This training is designed to be administered by the Lead TAs or isntructors who will help you secure the needed equipment. If for any reason you are completing this independently, you may go to the **Equipment Checkout** desk in the back right corner of the Common Labs and request to check out an individual ECEN 248 kit. You must ask for both the **breadboard kit** and **zybo board kit**.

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

> **Debugging Tip**: **Recognizing Shorts.** The screen reads what the power supply is actually providing. If the voltage is much lower than what was set (i.e. Supply is set to 5V but is reading ~1V), this usually indicated a **short from VDD to GND**. *Always turn off the channel before debugging the circuit and watch out for hot components*. 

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

For this exercise, you will implement the following logic expressions from lab 2 on the breadboard. The expression represents the 3-bit binary profit amount (P) for a farm with Hogs (H), Chicken (I), Cows (C), and (S)

#### Logic Expressions
```
P0 = I + H + CS
P1 = H xor S + CI
P2 = (IC)' + HS
```

Follow the general layout below when placing ICs (integrated circuits) on the breadboard. The manuals direct the students to use this layout to make it easier for TAs/PTs to help and check each student.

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

<!-- TODO add truth table-->

[↑ Back to contents](#contents)

---

## Lab Computer Setup

Labs 5 and onwards will require access to the Linux computers in lab.

### Signing In to the Lab Computers

To use the Linux Computers in lab or access Texas A&M's CPU server, [Olympus](https://docs.ao.tamu.edu/docs/category/olympus/), you must do a one time [Home Directory Setup](https://tamuengr.atlassian.net/wiki/spaces/helpdesk/pages/1986396173/Home-Directory+Setup). The **network drive** accessed during the home directory setup will allow you to interect with the files in the home directory from your personal computer.

After the home directory has been setup, only students who are enrolled in a course that uses the Common Labs spaces will have automatic access to the computers in lab. The ECEN248 team will request access from IT for all ECEN248 TA/PTs to use the lab computers. 

Log in with your **NetID** (*NOT your UIN*) and password. 

### Getting the Starter Files
1. Download the starter files: **[`248NeededFiles.zip`](files/248NeededFiles.zip)**
2. Unzip the files to a new folder, `VerilogFiles`
```sh
mkdir VerilogFiles
unzip ~/Downloads/248NeededFiles.zip -d ~/VerilogFiles/ 
```
3. Create a workspace for your experiment files from your home directory:
```sh
mkdir ecen248
```

The lab manuals will teach students how to copy provided files into folder by first moving to the destination folder and using the `.` shorthand to signify copy item to my current directory..
```sh
cd <project_folder>
cp <testbench_file1.v> .
cp <another_needed_file> . 
...
```
> **Debugging TIP**: For many students, this will be their first time interacting with a Linux machine. Common mistakes are missing spaces or period, missing the first `/`, and forgetting to press `Enter` between commands. 

[↑ Back to contents](#contents)

---

## Vivado Projects

Vivado is a platform for coding RTL and running simulation and synthesis for FPGAs. For all labs using Vivado (labs 5-11), the steps to start Vivado and create a new project will remain the same. 

An [ECEN248 troubleshooting webpage](https://tamu-ecen248.github.io/ECEN248_lab_troubleshooting/) will be available to students to help with common bugs in labs. Before the start of lab 5, you should use the page to familiarize yourself with the common bugs and fixes to be ready for.

### Starting Vivado
1. Open a new terminal window
2. Run the following commands:
    ```sh
    source /opt/coe/Xilinx/Vivado/2023.1/settings64.sh
    vivado
    ```
### Creating a Project
1. In Vivado, go to `New Project` and click `Next`
2. Add the **project name** `ECEN248_Lab_Training`
3. To select the `ecen248` folder as your **project location**, you must **type** it manually. 
> **Do NOT press he three dots when choosing a project location**. This will cause Vivado to freeze. Anytime Vivado freezes, go to `System Monitor`, rght click on Vivado, select `kill`, and restart Vivado.
3. Press `Next` until you get to Default Part. 
4. Under `Boards`, select the **[Zybo Z7-10 FPGA board](https://digilent.com/reference/_media/reference/programmable-logic/zybo-z7/zybo-z7_rm.pdf)**.
> **Debugging TIP**: If you or a student cannot find the board, visit: [ECEN248_lab_troublshooting/Cannot_Find_Zybo_Board](https://tamu-ecen248.github.io/ECEN248_lab_troubleshooting/Cannot_Find_Zybo_board.html)
5. Press `Next` then `Finish`.

[↑ Back to contents](#contents)

---

## Verilog, Synthesis, and Oscilloscope Practice (Lab 8--experiment part 1)

Lab 8 covers all of the different exercises in labs 5-11, so we will use this to prepare for the Verilog labs. For experiment part 1, you will create a clock divider in Verilog, synthesize it to the **[Zybo Z7-10 FPGA board](https://digilent.com/reference/_media/reference/programmable-logic/zybo-z7/zybo-z7_rm.pdf)**, and observe the signal traces using the **Logic Analyzer** on the **Oscilloscope**.

<p align='center'><img src='images/ECEN248_lab8_overview.png' width='66%'></p>

### 1. Create clock_divider.v
1. With the project open, go to `file` -> `Add Sources` -> Select `Add or create **design** sources` -> `Next` -> `Create File`
2. For the **file name**, type `clock_divider`. *Do not include a file extension--`.v` will automatically be appended to the name.*
3. Type the following code into `clock_divider.v`:
```v
module clock_divider(ClkOut, ClkIn);
 
    output wire [3:0] ClkOut; // four different slow clks
    input wire ClkIn; // fast Clk signal
    
    parameter n=5; 
    reg [n:0] Count;

    // counter
    always @(posedge ClkIn)
        Count <= Count + 1;

    assign ClkOut [3:0] = Count [n:n-3]; // take top 4 MSBs of count
endmodule 
```

### 2. Synthesizing Design and Programming the Zybo Board
To program the Zybo Board, the design source needs a corresponding **XDC** file (Constraint file). The XDC for this lab is provided in the starter code. Complete [Getting the Starter Files](#Getting the Starter Files) if you havn't already.

1. **Copy** the XDC file to the **project folder** (*this does not add it to the project yet*)
    ```sh
    cd ~/ecen248/ECEN248_Lab_Training
    cp ~/VerilogFiles/clock_divider.XDC
    ```
2. **Add** the XDC file to the **project**
    - With the project open, go to `file` -> `Add Sources` -> Select `Add or create **design** sources` -> `Next` -> `Add File`
    - Select the XDC file
3. **Generate Bitstream** (run synthesis)
    - Make sure the **Design Source** is set as top. It should be bolded with the 3 boxes next to the name. To set it as top, right click on the file name and click `set as top`.
    - Then go to `Flow` -> `Generate Bistream`. This will take a few minutes.
> **Debugging Tip**: **Synthesis Failure.** If you or a student enounter difficulties generating a bitstream, visit: [Bistream Fails to Generate](https://tamu-ecen248.github.io/ECEN248_lab_troubleshooting/Bitstream_Fails_to_Generate.html)
4. **Program the Zybo Board**
    - Connect the **Data cable** and **power cable** to the Zybo board. The data cable will connect to a USB-A port on the computer. Make sure the Zybo board is on (the red LED will on).
    <p align='center'><img src='images/Zybo-z7-10-cable-connections.png' width='66%'></P>
    - In the **Flow Manager** on the left hand side, click `Open Hardware Manager` -> `Open New Target` -> `Next` -> `Local Server` -> `Next`
    - Click the **Diligent** entry under **Hardware Targes**
> **Debugging Tip**: **Cannot Connect to Zybo Board.** If there are no targets available or you fail to open the winder, visit: [Cannot Connect to Zybo Board](https://tamu-ecen248.github.io/ECEN248_lab_troubleshooting/Cannot_Connect_to_Zybo_Board.html)
    - Click `Program Device`. The LED on the board should turn **green** upon successful programming.

### 3. Measuring the Output with the Logic Analyzer (Oscilloscope)

With the Zyo board programmed, 

### Connecting the Logic Analyzer Cables
*Content coming soon.*

<p align='center'><img src='images/LogicAnalyzerCableGroups.jpeg' width='45%'><img src='images/LogicAnalyzerCables.jpeg' width='45%'></p>

<p align='center'><img src='images/LogicAnalyzerCableConnector.jpeg' width='26%'><img src='images/LogicAnalyzerCable3_4ths.jpeg' width='25%'><img src='images/LogicAnalyzerCableProfile.jpeg' width='39%'></p>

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

<!--TODO: dont forget to disable other XDC-->
### Overview
<!-- TODO: hierarchical design and Zybo board programming -->
*Content coming soon.*

<p align='center'><img src='images/lab8_toplevel_schematic.png' width='66%'></p>

### Common Mistakes
<!-- TODO: module names, port definitions, what is set as top, XDC typos. Start from the part 1 XDC and change the names instead of writing a new one. -->
*Content coming soon.*

[↑ Back to contents](#contents)

---

### Accessing Olympus Software from Home
<!-- TODO: Olympus / home directory as a network drive -->
*Content coming soon.*

