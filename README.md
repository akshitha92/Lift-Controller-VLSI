# Lift Controller VLSI – Lift Group Dispatcher

A Verilog-based Lift Group Dispatcher implemented using Synopsys Design Compiler and Synopsys IC Compiler II (ICC2), demonstrating RTL design, logic synthesis, and physical design implementation.

## Project Overview

This project implements a lift group dispatcher and lift-car control logic using Verilog HDL.

The system consists of a group dispatcher that manages lift requests and individual lift-car control logic that handles the movement and operation of each lift.

The design is taken through a complete digital VLSI implementation flow, from RTL development and functional simulation to synthesis, floorplanning, placement, routing, and GDSII generation.

## Design Architecture

The RTL design contains two main modules:

- **group_dispatcher:** Hanerrorr dles lift request allocation and dispatching based on the control logic.
- **lift_car:** Implements individual lift-car control logic, including floor position and movement direction.

The design uses Verilog HDL for modular digital system implementation.

Refer to the `rtl/` directory for the complete RTL source code.

## Tools and Technologies

| Category              | Technology               |
| --------------------- | ------------------------ |
| HDL                   | Verilog HDL              |
| Simulation            | Synopsys VCS             |
| Waveform Analysis     | Synopsys Verdi           |
| Logic Synthesis       | Synopsys Design Compiler |
| Physical Design       | Synopsys IC Compiler II  |
| Standard Cell Library | NanGate 45 nm            |
| Operating System      | Rocky Linux              |

## Project Directory Structure

```text
Lift-Controller-VLSI/
│
├── rtl/
│   └── lift_group_dispatcher.v
│
├── tb/
│   └── tb_lift_group_dispatcher.v
│
├── synthesis/
│   ├── netlist.v
│   ├── constraints.sdc
│   ├── li.area
│   ├── li.timing
│   └── li.power
│
├── physical_design/
│   ├── lift_group_dispatcher_routed.v
│   ├── lift_group_dispatcher_routed.sdf
│   ├── lift_group_dispatcher.gds
│   ├── qor.rpt
│   ├── timing.rpt
│   ├── power.rpt
│   ├── drc.rpt
│   └── lvs.rpt
│
├── screenshots/
│   ├── lift_waveform_1.png
│   ├── lift_waveform_2.png
│   ├── lift_block_diagram.png
│   ├── lift_synthesis_1.png
│   ├── lift_synthesis_2.png
│   ├── lift_icc2.png
│   └── lift_lvs.png
│
├── run_synth.tcl
└── run_icc2.tcl
```

## Implementation Flow

The project follows the digital VLSI design flow:

1. RTL design using Verilog HDL.
2. Functional verification using a Verilog testbench.
3. Simulation and waveform analysis.
4. Logic synthesis using Synopsys Design Compiler.
5. Floorplanning using Synopsys ICC2.
6. Placement and clock/power planning as configured in the physical design flow.
7. Routing and physical verification.
8. Generation of routed Verilog, timing reports, and GDSII layout.

## Implementation Screenshots

### 1. Lift Waveform

The following waveforms demonstrate the functional simulation of the lift group dispatcher. Waveform 2 continues the simulation shown in Waveform 1.


![Lift Waveform 1](screenshots/lift_waveform_1.png)

![Lift Waveform 2](screenshots/lift_waveform_2.png)


### 2. Lift Block Diagram

Block-level representation of the lift group dispatcher and lift-car control architecture.
![Lift Block Diagram](screenshots/lift_block_diagram.png)


### 3. Synthesis Results

Synthesis implementation using Synopsys Design Compiler, showing the synthesized design and related results.


![Synthesis Result 1](screenshots/lift_synthesis_1.png)

![Synthesis Result 2](screenshots/lift_synthesis_2.png)


### 4. Physical Design – ICC2

Physical design implementation using Synopsys IC Compiler II (ICC2).
![ICC2 Physical Design](screenshots/lift_icc2.png)


### 5. LVS Verification

LVS verification results from the physical design flow.
![LVS Verification](screenshots/lift_lvs.png)


## Physical Design Results

The available ICC2 reports show the following results:

| Parameter              | Result          |
| ---------------------- | --------------- |
| GDSII Generation       | Completed       |
| Routed Nets            | 983             |
| Routing DRC Violations | 0               |
| LVS Open Nets          | 2 (VDD and VSS) |
| LVS Short Violations   | 0               |

**LVS Status:** The current LVS report identifies two open nets associated with VDD and VSS. Therefore, the design has not yet achieved a clean LVS result. The physical verification flow still requires power/ground connectivity correction.

## Generated Output Files

Important implementation outputs include:

- `physical_design/lift_group_dispatcher.gds` – GDSII layout database.
- `physical_design/lift_group_dispatcher_routed.v` – Routed Verilog netlist.
- `physical_design/lift_group_dispatcher_routed.sdf` – Timing annotation file.
- `physical_design/timing.rpt` – Timing analysis report.
- `physical_design/power.rpt` – Power analysis report.
- `physical_design/drc.rpt` – Design Rule Check report.
- `physical_design/lvs.rpt` – Layout Versus Schematic report.

The generated GDSII file can be opened using a compatible layout viewer such as KLayout.

## Learning Outcomes

Through this project, I gained practical exposure to:

- Modular RTL development using Verilog HDL.
- Digital system simulation and waveform analysis.
- Logic synthesis and technology mapping.
- Understanding standard-cell libraries.
- Physical design implementation using Synopsys ICC2.
- Placement and routing concepts.
- Timing, power, DRC, and LVS report analysis.
- GDSII generation and physical design verification.

## Notes

The TCL scripts contain environment-specific Synopsys and PDK paths. These paths must be updated according to the target installation before executing the scripts.

This project is intended for educational purposes and VLSI design portfolio demonstration.

## Author

**Akshitha**

Electronics and Communication Engineering

[GitHub Profile](https://github.com/akshitha92)

