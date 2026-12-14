# Lift Controller VLSI Design

A Verilog-based lift group dispatcher implemented using Synopsys Design Compiler and Synopsys IC Compiler II (ICC2).

## Project Overview

This project implements a lift group dispatcher and lift-car control logic using Verilog HDL. The design is taken through RTL development, synthesis, and physical-design implementation.

The goal is to demonstrate a complete digital VLSI design flow, from RTL to a routed layout database.

## Design Architecture

The RTL contains two main modules:

- `group_dispatcher` – handles lift request dispatching.
- `lift_car` – implements individual lift-car control logic.

See the source code in the `rtl/` directory for the detailed implementation.

## Tools and Technology

- Verilog HDL
- Synopsys Design Compiler
- Synopsys IC Compiler II (ICC2)
- NanGate 45 nm standard-cell library
- Rocky Linux

## Project Structure

```text
Lift-Controller-VLSI/
├── rtl/
│   └── lift_group_dispatcher.v
├── tb/
│   └── tb_lift_group_dispatcher.v
├── synthesis/
│   ├── netlist.v
│   ├── constraints.sdc
│   ├── li.area
│   ├── li.timing
│   └── li.power
├── physical_design/
│   ├── lift_group_dispatcher_routed.v
│   ├── lift_group_dispatcher_routed.sdf
│   ├── lift_group_dispatcher.gds
│   ├── qor.rpt
│   ├── timing.rpt
│   ├── power.rpt
│   ├── drc.rpt
│   └── lvs.rpt
├── run_synth.tcl
└── run_icc2.tcl
```

## Implementation Flow

1. RTL design using Verilog.
2. Functional simulation using the testbench.
3. Logic synthesis using Synopsys Design Compiler.
4. Floorplanning and physical implementation using ICC2.
5. Placement and routing.
6. Generation of routed Verilog, timing reports, and GDSII layout.

## Physical Design Results

The available ICC2 reports show:

| Check | Result |
|---|---|
| GDSII generation | Completed |
| Routed nets | 983 |
| Routing DRC violations | 0 |
| LVS open nets | 2 (VDD and VSS) |
| LVS short violations | 0 |

**Important:** The LVS report identifies open VDD and VSS nets because valid top-level PG pin shapes are missing. Therefore, LVS is not yet clean. The DRC report also contains warnings about unplaced VDD and VSS ports.

## Output Files

- `physical_design/lift_group_dispatcher.gds` – generated GDSII layout.
- `physical_design/lift_group_dispatcher_routed.v` – routed Verilog netlist.
- `physical_design/timing.rpt` – timing report.
- `physical_design/power.rpt` – power report.
- `physical_design/drc.rpt` – routing DRC report.
- `physical_design/lvs.rpt` – LVS report.

The GDSII file can be downloaded and opened using a compatible layout viewer such as KLayout.

## Notes

The TCL scripts currently contain environment-specific Synopsys and PDK paths. Update these paths to match your own installation before running the flow.

This project is intended for educational and portfolio demonstration purposes.
