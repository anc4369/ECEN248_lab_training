---
title: Home
---

# ECEN248 Lab Training

## Contents

1. [Before You Start](#before-you-start)
2. [Breadboarding Equipment](#breadboarding-equipment)
3. [Breadboard Practice (Lab 2)](#breadboard-practice-lab-2)
4. [Lab Computer Setup](#lab-computer-setup)
5. [Vivado Projects](#vivado-projects)
6. [Verilog, Synthesis, and Oscilloscope Practice (Lab 8--experiment part 1)](#verilog-synthesis-and-oscilloscope-practice-lab-8--experiment-part-1)
7. [Hierarchical Design Practice (Lab 8--experiment part 2)](#hierarchical-design-practice-lab-8--experiment-part-2)

---

## Before You Start

### What This Training Assumes
This training assumes introductory breadboarding and RTL experience.

### Checking Out an ECEN248 Lab Kit
This training is designed to be administered by the Lead TAs or instructors who will help you secure the needed equipment. If for any reason you are completing this independently, you may go to the **Equipment Checkout** desk in the back right corner of the Common Labs and request to check out an individual ECEN 248 kit. You must ask for both the **breadboard kit** and **zybo board kit**.

[↑ Back to contents](#contents)

---

## Breadboarding Equipment

### DC Power Supply

All breadboarding labs will use the DC power supply to supply power to breadboards.

<p align='center'><img src='images/DC-power-supply.png' width='66%'></p>

1. Turn on the **power supply**.
2. Set **channel 1** to **5V, 0.1A**. These are the settings for all breadboarding labs.
    - Use the numbered softkeys to switch between channels.
    - Type the value and press `enter` to update the value.
    - To supply power to the ports, press `on` above the corresponding channel. *Wait to do this until after the breadboard is setup.*
3. Connect the leads to the red and black port for **channel 1**.

> **Debugging Tip**: **Recognizing Shorts.** The screen reads what the power supply is actually providing. If the voltage is much lower than what was set (i.e. Supply is set to 5V but is reading ~1V), this usually indicates a **short from VDD to GND**. *Always turn off the channel before debugging the circuit and watch out for hot components*.

### Multimeter

All breadboarding labs will use the multimeter to measure DC voltages on the breadboards.

<p align='center'><img src='images/multimeter.png' width='66%'></p>

- Turn on the **multimeter**.
- Make sure `DCV` is selected if not already.
- Connect the red and black leads to the top right and middle right ports. If a student is not reading any voltage, check to make sure they connected to the correct ports.

> **Debugging Tip**: The multimeter automatically adjusts units between **mV** and **V**; Students sometimes will see ~50 *mV*, misinterpret this as 50 V, and mark it as a high signal.

[↑ Back to contents](#contents)

---

## Breadboard Practice (Lab 2)

For this exercise, you will implement the following logic expressions from lab 2 on the breadboard. The expressions represent the 3-bit binary profit amount (P) for a farm with Hogs (H), Chickens (I), Cows (C), and Sheep (S).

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

    > **Debugging Tip**: Students often miss that power rails (continuous red/blue lines) are isolated from each other. In order to use other power rails on the board, you must use wires to connect them.

2. Check Power Supply with Multimeter
    - Connect the **black lead** of the **multimeter** to **GND**. Make sure students know that this will always stay at **GND** when measuring voltage.
    - Connect the **red lead** of the **multimeter** to **VDD**.
    - Press the yellow `on` softkey on the **power supply** to turn on *channel 1*.
    - The voltage should read close to **5 V**.
    - Press the yellow `on` softkey again to turn off *channel 1*.

3. Place the ICs on the Breadboard.
    - Following the suggested layout, place the ICs on the breadboard.
    - **ALWAYS orient the IC with the notch at the top**. Make sure to emphasize this to the students--a flipped IC will cause the IC to heat up and may melt the breadboard. If this occurs, let everything cool and notify lab staff so the breadboard and IC can be replaced.

    > **Debugging Tip**: Check the identifier on the IC matches the logic gate you are looking for; ICs are sometimes placed into the wrong bins.

4. Connect ICs to VDD and GND
    - Reference the pinout diagrams in the lab kits.
    - Use wires to extend **VDD** and **GND** to the vertical power rails next to the ICs. This is optional, but will help keep the breadboard organized and clean.
    - Use wires to connect the **VDD pins** on the IC to **VDD** and **GND pins** to **GND**.

5. Implement Logic Expressions--*Check as you go*
    - **inputs**: Each expression shares the same inputs. All inputs can be supplied from one row per variable following the suggested layout. This allows inputs to be toggled with a single wire connected to either **VDD** (logic '1') or **GND** (logic '0').
    - **outputs**: Each output should be connected to an LED placed according to the suggested layout. The long LED wire should connect to the output and the short wire to **GND**. When testing outputs with the multimeter, remove LEDs as they will drop the high voltages to **~0.7 V**.
    <!-- insert image of LED?-->
    - Build each logic expression (P0, P1, P2) *one at a time*. Make sure to use the **multimeter** to check each gate and expression **as you build**. Don't forget to turn on *channel 1* before checking voltages.

    > **Debugging Tip**: **Check for VDD and GND.** Use the **multimeter** to check the **VDD** and **GND** pins of each IC.

    > **Debugging Tip**: **Check LEDs.** If an LED is not lighting up when it is supposed to, first double check that it was oriented correctly. If it still does not light up, remove the LED and check the output with a **multimeter**. If the multimeter reads high, then the LED was likely broken.

    > **Debugging Tip**: **Check and Replace ICs.** It is possible that ICs can be damaged from previous lab sections. When you are tracing logic, if you come across a gate that is not behaving as expected after checking your wiring, you may take it to the **Equipment Checkout** to exchange it for a new one.

6. Check the Final Circuit
    - Using the partially complete truth table, check that your circuit behaves as expected. For lab 2, students will fill out the missing rows on their own.
    - Emphasize to students that this should NOT be their first time checking the circuit, but they should instead check and ask questions as they build.

<!-- TODO add truth table-->

[↑ Back to contents](#contents)

---

## Lab Computer Setup

Labs 5 and onwards will require access to the Linux computers in lab.

### Signing In to the Lab Computers

To use the Linux Computers in lab or access Texas A&M's CPU server, [Olympus](https://docs.ao.tamu.edu/docs/category/olympus/), you must do a one time [Home Directory Setup](https://tamuengr.atlassian.net/wiki/spaces/helpdesk/pages/1986396173/Home-Directory+Setup). The **network drive** accessed during the home directory setup will allow you to interact with the files in the home directory from your personal computer.

After the home directory has been setup, only students who are enrolled in a course that uses the Common Labs spaces will have automatic access to the computers in lab. The ECEN248 team will request access from IT for all ECEN248 TA/PTs to use the lab computers.

Log in with your **NetID** (*NOT your UIN*) and password.

### Accessing Olympus Software from Home
<!-- TODO: Olympus / home directory as a network drive -->
*Content coming soon.*

### Getting the Starter Files
1. Download the starter files: **[`248NeededFiles.zip`](files/248NeededFiles.zip)**
2. Unzip the files to a new folder, `VerilogFiles`. The files will be inside `~/VerilogFiles/248NeededFiles/`.

    ```sh
    mkdir ~/VerilogFiles
    unzip ~/Downloads/248NeededFiles.zip -d ~/VerilogFiles/
    ```

3. Create a workspace for your experiment files from your home directory:

    ```sh
    mkdir ~/ecen248
    ```

The lab manuals will teach students how to copy provided files into a folder by first moving to the destination folder and using the `.` shorthand to signify "copy the item to my current directory."
```sh
cd <project_folder>
cp <testbench_file1.v> .
cp <another_needed_file> .
...
```
> **Debugging Tip**: For many students, this will be their first time interacting with a Linux machine. Common mistakes are missing spaces or periods, missing the first `/`, and forgetting to press `Enter` between commands.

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

    > **Do NOT press the three dots when choosing a project location**. This will cause Vivado to freeze. Anytime Vivado freezes, go to `System Monitor`, right click on Vivado, select `kill`, and restart Vivado.

4. Press `Next` until you get to Default Part.
5. Under `Boards`, select the **[Zybo Z7-10 FPGA board](https://digilent.com/reference/_media/reference/programmable-logic/zybo-z7/zybo-z7_rm.pdf)**.

    > **Debugging Tip**: If you or a student cannot find the board, visit: [ECEN248_lab_troubleshooting/Cannot_Find_Zybo_Board](https://tamu-ecen248.github.io/ECEN248_lab_troubleshooting/Cannot_Find_Zybo_board.html)

6. Press `Next` then `Finish`.

[↑ Back to contents](#contents)

---

## Verilog, Synthesis, and Oscilloscope Practice (Lab 8--experiment part 1)

Lab 8 covers all of the different exercises in labs 5-11, so we will use this to prepare for the Verilog labs. For experiment part 1, you will create a clock divider in Verilog, synthesize it to the **[Zybo Z7-10 FPGA board](https://digilent.com/reference/_media/reference/programmable-logic/zybo-z7/zybo-z7_rm.pdf)**, and observe the signal traces using the **Logic Analyzer** on the **Oscilloscope**.

### 1. Create clock_divider.v
1. With the project open, go to `File` -> `Add Sources` -> Select `Add or create design sources` -> `Next` -> `Create File`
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
To program the Zybo Board, the design source needs a corresponding **XDC** file (Constraint file). The XDC for this lab is provided in the starter code. Complete [Getting the Starter Files](#getting-the-starter-files) if you haven't already.

1. **Copy** the XDC file to the **project folder** (*this does not add it to the project yet*)

    ```sh
    cd ~/ecen248/ECEN248_Lab_Training
    cp ~/VerilogFiles/248NeededFiles/clock_divider.xdc .
    ```

2. **Add** the XDC file to the **project**
    - With the project open, go to `File` -> `Add Sources` -> Select `Add or create constraints` -> `Next` -> `Add Files`
    - Select the XDC file
3. **Generate Bitstream** (run synthesis)
    - Make sure the **Design Source** is set as top. It should be bolded with the 3 boxes next to the name. To set it as top, right click on the file name and click `Set as Top`.
    - Then go to `Flow` -> `Generate Bitstream`. This will take a few minutes.

    > **Debugging Tip**: **Synthesis Failure.** If you or a student encounter difficulties generating a bitstream, visit: [Bitstream Fails to Generate](https://tamu-ecen248.github.io/ECEN248_lab_troubleshooting/Bitstream_Fails_to_Generate.html)

4. **Program the Zybo Board**
    - Connect the **Data cable** and **power cable** to the Zybo board. The data cable will connect to a USB-A port on the computer. Make sure the Zybo board is on (the red LED will turn on).

    <p align='center'><img src='images/Zybo-z7-10-cable-connections.png' width='66%'></p>

    - In the **Flow Navigator** on the left hand side, click `Open Hardware Manager` -> `Open Target` -> `Open New Target` -> `Next` -> `Local Server` -> `Next`
    - Click the **Digilent** entry under **Hardware Targets**

    > **Debugging Tip**: **Cannot Connect to Zybo Board.** If there are no targets available or you fail to open the window, visit: [Cannot Connect to Zybo Board](https://tamu-ecen248.github.io/ECEN248_lab_troubleshooting/Cannot_Connect_to_Zybo_Board.html)

    - Click `Program Device`. The LED on the board should turn **green** upon successful programming.

### 3. Measuring the Output with the Logic Analyzer (Oscilloscope)

The counter outputs toggle far too quickly to see on an LED, so we will use the **Logic Analyzer** built into the oscilloscope. The logic analyzer can probe up to 16 digital signals at once and group them into buses. We will use the following setup to view the four `ClkOut` signals:

<p align='center'><img src='images/ECEN248_lab8_overview.png' width='66%'></p>

#### Connecting the Logic Analyzer Cables

1. **Turn off the Zybo board** before connecting anything to it.
2. Connect the large end of the logic analyzer cable to the `DIGITAL` port on the front of the oscilloscope. Both the port and the cable connector have a **notch on the top** that must be aligned.

    <p align='center'><img src='images/LogicAnalyzerPort.jpeg' width='45%'></p>

    > **Debugging Tip**: Check that none of the pins in the port or connector are bent before plugging it in. If they are, notify lab staff.

3. Find **channels 0-3** on the other end of the cable using the labeled channel groups. Each channel ends in a connector with a **signal** wire and a **GND** wire.

    <p align='center'><img src='images/LogicAnalyzerCableGroups.jpeg' width='45%'><img src='images/LogicAnalyzerCables.jpeg' width='45%'></p>

    <p align='center'><img src='images/LogicAnalyzerCableConnector.jpeg' width='26%'><img src='images/LogicAnalyzerCable3_4ths.jpeg' width='25%'><img src='images/LogicAnalyzerCableProfile.jpeg' width='39%'></p>

    > **Debugging Tip**: Trace each wire from its labeled group to the end of the channel. If the wires get tangled, the signals will show up in the wrong order on the screen.

4. Read `clock_divider.xdc` to find which **JC** pin each `ClkOut` signal is mapped to. The JC connector is the **third Pmod port from the left** on the bottom of the Zybo board.

    <p align='center'><img src='images/Zybo-z7-10-lab8.png' width='66%'></p>

    The mapping uses the following syntax, where `ClkOut[1]` is sent to pin `V15`:

    ```tcl
    set_property PACKAGE_PIN V15 [get_ports {ClkOut[1]}]
    ```

    | Signal | JC Pin | Logic Analyzer Channel |
    |---|---|---|
    | `ClkOut[0]` | `W15` | Channel 0 |
    | `ClkOut[1]` | `V15` | Channel 1 |
    | `ClkOut[2]` | `T10` | Channel 2 |
    | `ClkOut[3]` | `T11` | Channel 3 |

    > **Debugging Tip**: The signals are **not mapped to the JC pins in order**. Students who wire the pins left to right without reading the XDC will see their clock signals out of order.

5. Use the breadboard and wires to make the connections in the schematic below:
    - Connect the **JC GND** pin to a power rail, then connect the **GND** wire of channels 0-3 to that rail.
    - Connect each `ClkOut` pin to its own row on the breadboard, and connect the **signal** wire of the matching channel to that row (`ClkOut[0]` to Channel 0 and so forth).

    <p align='center'><img src='images/ECEN248_lab8_schematic.png' width='66%'></p>

#### Oscilloscope Controls

The highlighted controls below are the ones used in this lab. Our lab uses the InfiniiVision 3000 series, but the 2000 series in the student manuals has a similar layout.

<p align='center'><img src='images/oscilloscope.png' width='66%'></p>

- **Horizontal knob** (large, top left of the controls): turn to zoom in or out in time. Push to switch between coarse and fine steps.
- **Run/Stop**: **green** captures new data (running); **red** freezes the display (stopped). While running, the waveforms often look like they are speeding by or glitchy. Stop the scope (red) before reading or measuring them.
- **Default Setup**: resets the scope. Press `Digital` afterward to bring back the logic analyzer waveforms.
- **Auto Scale**: automatically adjusts the scale to fit the signals.
- **Digital key**: turns the digital waveforms on or off. The arrow beside it must be lit for the two knobs on the far right to control them.
    - **Upper far-right knob**: turn to select a digital waveform. The selected one turns red.
    - **Lower far-right knob**: turn to move the red waveform up or down.
- **Cursors key**: turns the cursors on or off and opens their menu.
- **Cursors knob**:
    - Push to open the cursor list.
    - Turn to highlight X1, X2, or X1 X2 linked (fixed gap).
    - Push again to confirm.
    - Turn to move your selection.

<!-- <p align='center'><img src='images/LogicAnalyzerControls.jpeg' width='40%'></p> -->

#### Setting Up the Logic Analyzer

1. Turn on the oscilloscope (sometimes it will already be on) and press the `Digital` button.
2. Press the `Channel` softkey. Check channels **D0 to D3** and uncheck all the other channels. Turn the **Entry knob** to choose a channel and press it to check/uncheck.
3. Label the channels. In the top left of the screen, touch the menu icon -> `Setup` -> `Channel Labels`.
    - Tap `D0` on the left of the waveforms, press the `New Label` softkey, type `COUNT2`, and press `Apply New Label`.
    - Repeat to label `D1` as `COUNT3`, `D2` as `COUNT4`, and `D3` as `COUNT5`.
    - The labels are `COUNT2`-`COUNT5` instead of `ClkOut[0]`-`ClkOut[3]` because the clocks are the 4 most significant bits of the 6-bit `Count` in `clock_divider.v`.
4. Turn on the Zybo board and program it with the bitstream (see step 2.4 above).
5. Press `Run/Stop` so that it is **green** to capture. You should see four clock signals. Press `Auto Scale` or use the **Horizontal knob** to adjust the horizontal scale.
6. Press `Run/Stop` again so that it is **red** to pause. The waveforms will be clear while stopped.

Read the waveforms from bottom to top as a binary number. The bottom signal (`ClkOut[0]`) is the least significant bit and should toggle the fastest, and the four signals together should count up by 1 at each step.

<p align='center'><img src='images/ECEN248_lab8_ClockSignal.png' width='66%'></p>

> **Debugging Tip**: **Signals Out of Order.** If the count does not go up by 1 at each step, the channels are likely out of order. Check the wiring against the XDC table above, then check for tangled wires in the cable.

> **Debugging Tip**: **No Signals.** Make sure the board was programmed *after* it was turned on, `Run/Stop` was set to green to capture, and every channel's GND wire is connected to the JC GND.

#### Measuring Periods with the Cursors

1. Make sure `Run/Stop` is **red** so the waveforms are paused.
2. Press the `Cursors` button.
3. Use the **Cursors knob** to select and move the **X1** and **X2** cursors. The time between them is shown as **ΔX** on the right side of the screen.
4. Measure the period of each signal (`COUNT2`-`COUNT5`).

> **Debugging Tip**: A period is the time **between rising edges**. Students often measure only the width of the high pulse, which is half of the period.

#### Viewing the Count as a Bus

1. Press the `Digital` button, then the `Bus` softkey, and check **Bus1**.
2. Press the `Channel` softkey and select **D0, D1, D2, D3**.
3. Press `Run/Stop` so that it is **green** to capture, then press it again so that it is **red** to pause. The bus shows the count as a hexadecimal value.

<p align='center'><img src='images/bus_example.png' width='45%'></p>

> **Debugging Tip**: If there are no numbers in the bus "bubbles," the horizontal scale is too compressed. Use the **Horizontal knob** to zoom in.

#### Oscilloscopes Without a Touchscreen

Some oscilloscopes in lab do not have a touchscreen. Use the following controls instead:

- **Softkeys** (six gray buttons under the screen): press the one directly below the menu option you want.
- **Entry knob** (dark box right of the screen): turn to move through the choices. Push if the menu needs a click.
- **Back button** (left of the softkeys): goes up one menu level.
- **Change the cursor mode**: press `Cursors`, press the `Mode` softkey, then turn the Entry knob to `Manual`, `Binary`, or `Hex`.
- **Turn one digital channel on or off**: press `Digital`, turn the Entry knob to the channel, then push it.

[↑ Back to contents](#contents)

---

## Hierarchical Design Practice (Lab 8--experiment part 2)

For experiment part 2, you will build a three-bit up-counter from half adders and drive it with a slower version of the clock divider from part 1. The count will be shown on the LEDs of the Zybo board. This part practices the mistakes students make most often in labs 5-11: **module names, port definitions, what is set as top, and XDC typos**.

<p align='center'><img src='images/lab8_toplevel_schematic.png' width='66%'></p>

The design is made of modules inside of modules (hierarchical design):
```
top_level                 (top_level.v)  <- set as top for synthesis
├── clock_divider         (clock_divider.v)
└── up_counter            (up_counter.v)
    └── Threebit_counter  (up_counter.v)
        └── half_adder x3 (half_adder.v)
```

### 1. Disable the Part 1 XDC
Part 2 uses a new XDC, `top_level.xdc`. In the `Sources` window under `Constraints`, right click `clock_divider.xdc` and select `Disable File`.

> **Debugging Tip**: Only **one** XDC should be active. The part 1 XDC maps ports (`ClkIn`, `ClkOut`) that do not exist in `top_level`, which will cause errors during synthesis.

### 2. Create the Design Sources
1. Create `half_adder.v` using **dataflow** Verilog (`assign` statements):

    ```v
    module half_adder(S, Cout, A, B);
        // declare ports and describe the half adder with assign statements

    endmodule
    ```

2. Create `up_counter.v`. It contains **two modules** in the same file: `up_counter` (the flip-flops) and `Threebit_counter` (the three half adders).

    ```v
    module up_counter(Count, Carry2, En, Clk, Rst);
        output reg [2:0] Count;
        output wire Carry2;
        input wire En, Clk, Rst;

        wire [2:0] Sum;

        Threebit_counter my_counter(Sum, Carry2, Count, En);

        // asynchronous reset
        always @(posedge Clk or posedge Rst)
            if (Rst)
                Count <= 0;
            else
                Count <= Sum;
    endmodule

    module Threebit_counter(Sum, Carry2, Count, En);
        input wire En;
        input wire [2:0] Count;
        output wire [2:0] Sum;
        output wire Carry2;

        wire [2:0] Carry;

        // instantiate three half adders here (use Carry[0] for Carry0, and so forth)

        assign Carry2 = Carry[2];
    endmodule
    ```

3. Open `clock_divider.v` and change the parameter so that `Count` is **26 bits** wide. This divides the clock enough that the count can be seen on the LEDs.

    ```v
    parameter n=25;
    ```

> **Debugging Tip**: **Module Names and Port Order.** The module name in the code must match how it is instantiated--the file name does not matter. With positional port mapping, the order of the ports must match the module definition exactly (`S, Cout, A, B`).

### 3. Simulate the Up-Counter
1. Copy the testbench to the project folder and add it to the project as a **simulation source** (`Add or create simulation sources`).

    ```sh
    cd ~/ecen248/ECEN248_Lab_Training
    cp ~/VerilogFiles/248NeededFiles/up_counter_tb.v .
    ```

2. Under `Simulation Sources`, make sure `up_counter_tb` is set as top.
3. Run `Flow` -> `Run Simulation` -> `Run Behavioral Simulation` and check that the count goes up by 1 and rolls over after reaching its maximum value.

> **Debugging Tip**: If the simulation fails to run, visit: [Simulation Fails to Run](https://tamu-ecen248.github.io/ECEN248_lab_troubleshooting/Simulation_Fails_to_Run.html). If the waveforms are red or blue, visit: [Waveform Signals are X or Z](https://tamu-ecen248.github.io/ECEN248_lab_troubleshooting/Waveform_Signals_are_X_or_Z.html)

### 4. Create the Top-Level Module and XDC
1. Create `top_level.v`. Under `Design Sources`, right click `top_level` and select `Set as Top`.

    ```v
    module top_level(LEDs, SWs, BTNs, FastClk);
        // declare ports here (all wires):
        //   LEDs:    4-bit output, count in binary
        //   SWs:     2-bit input, selects 1 of 4 clock speeds
        //   BTNs:    2-bit input, enable and reset
        //   FastClk: 1-bit input, 125 MHz clock from the board

        wire [3:0] Clocks;
        reg SlowClk;

        // 4-to-1 mux
        always @(*)
            case (SWs)
                2'b00: SlowClk = Clocks[0];
                // finish the remaining 3 cases
            endcase

        // instantiate up_counter here (LEDs[2:0] = count, LEDs[3] = carry)

        clock_divider clk_div0(
            .ClkOut(Clocks),
            .ClkIn(FastClk)
        );
    endmodule
    ```

2. Create `top_level.xdc` with `File` -> `Add Sources` -> `Add or create constraints` -> `Create File`. Fill in the missing switch, button, and LED pins. The pin codes are printed on the Zybo board under each switch, button, and LED.

    ```tcl
    # Switches
    set_property PACKAGE_PIN G15 [get_ports {SWs[0]}]
    set_property IOSTANDARD LVCMOS33 [get_ports {SWs[0]}]

    # fill in SWs[1]

    # Buttons
    set_property PACKAGE_PIN K18 [get_ports {BTNs[0]}]
    set_property IOSTANDARD LVCMOS33 [get_ports {BTNs[0]}]

    # fill in BTNs[1]

    # LEDs
    set_property PACKAGE_PIN M14 [get_ports {LEDs[0]}]
    set_property IOSTANDARD LVCMOS33 [get_ports {LEDs[0]}]

    # fill in LEDs[1] and LEDs[2]

    set_property PACKAGE_PIN D18 [get_ports {LEDs[3]}]
    set_property IOSTANDARD LVCMOS33 [get_ports {LEDs[3]}]

    # 125 MHz clock
    set_property PACKAGE_PIN K17 [get_ports FastClk]
    set_property IOSTANDARD LVCMOS33 [get_ports FastClk]
    create_clock -add -name sys_clk_pin -period 8.00 -waveform {0 4} [get_ports FastClk]
    ```

> **Debugging Tip**: **XDC Typos.** XDC files are notorious for hard-to-catch typos. Copy a working line and only change the pin name (i.e. `G15`) and port name (i.e. `SWs[0]`) instead of typing each line from scratch. Port names must match the Verilog **exactly**--`fastclk` will not match `FastClk`.

> **Debugging Tip**: **Bit Widths.** Every port in the XDC must exist in the top module with the same bit width. Simulation will not catch an extra or missing bit, but synthesis will.

### 5. Program and Test the Zybo Board
1. Make sure `top_level` is set as top under `Design Sources` and only `top_level.xdc` is enabled, then `Generate Bitstream`.

    > **Debugging Tip**: Errors during **Synthesis** are usually from the Verilog code, while errors during **Implementation** are usually from the XDC. Read the `Messages` tab to see which file and line caused the error.

2. Program the Zybo board (same steps as [part 1](#verilog-synthesis-and-oscilloscope-practice-lab-8--experiment-part-1), step 2.4).
3. Hold the **enable** button and watch the LEDs count up in binary. Change the switches to change the counting speed, and press the **reset** button to restart the count.

> **Note**: Vivado will show warnings about a clock generated from combinational logic (the mux). This is expected for this lab; the clock is slow enough that the circuit still works.

### Common Mistakes
- **Module names**: the module name in the code does not match the instantiation or the testbench UUT.
- **Port definitions**: ports are in the wrong order, have the wrong bit width, or are declared as an input instead of an output (or vice versa).
- **Set as top**: the testbench must be top for simulation, and `top_level` must be top for synthesis.
- **XDC**: typos in pin or port names, or more than one XDC enabled.

[↑ Back to contents](#contents)
