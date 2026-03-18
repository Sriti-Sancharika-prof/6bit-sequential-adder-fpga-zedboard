# 6bit-sequential-adder-fpga-zedboard
RTL design, synthesis, power analysis and hardware validation of a 6-bit sequential adder implemented on ZedBoard FPGA.
# 6-bit Sequential Adder on FPGA (ZedBoard)

## Overview

This project presents the RTL design, synthesis, power analysis, and hardware validation of a 6-bit sequential adder implemented on the ZedBoard FPGA platform. The design demonstrates an efficient approach to multi-bit arithmetic using limited I/O resources through sequential operand loading.

## Design Description

The system captures 6-bit operands serially using a load-control mechanism managed by an FSM-based controller. After operand loading, the adder computes the sum and generates a carry-out signal. The design was implemented in Verilog and synthesized using Xilinx Vivado.

## Verification and Implementation

* Functional simulation verified correct operand loading and sum generation.
* Synthesized schematic confirms proper mapping of registers, adder logic, and control circuitry.
* I/O constraints were assigned using the Vivado I/O Planner.

## Power Analysis

Post-implementation power analysis indicates approximately **3.58 W on-chip power**, with dominant contribution from dynamic I/O activity.

## Hardware Validation

The design was successfully deployed on the ZedBoard FPGA and validated through LED-based output observation and physical board testing.

## Tools Used

* Xilinx Vivado
* Verilog HDL
* ZedBoard FPGA

## Files

* Simulation waveform
* Synthesized schematic
* Power analysis report
* Hardware implementation images
* Project documentation
