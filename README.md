# Task 2: 4-Bit Ripple Carry Adder using Verilog HDL

## Objective

To design and simulate a 4-bit Ripple Carry Adder (RCA) using Verilog HDL by connecting multiple 1-bit Full Adders.

## Tools Used

* Verilog HDL
* Icarus Verilog Simulator
* EDA Playground
* GitHub

## Description

A Ripple Carry Adder is a combinational circuit used to add two multi-bit binary numbers. It is constructed by cascading multiple 1-bit Full Adders. The carry output of one Full Adder is connected to the carry input of the next Full Adder.

In this project, a 4-bit Ripple Carry Adder was implemented using four 1-bit Full Adders. The design accepts two 4-bit inputs (A and B) and a carry input (Cin), producing a 4-bit Sum and a carry output (Cout).

## Files Included

* design.sv – Verilog implementation of Full Adder and 4-bit Ripple Carry Adder
* testbench.sv – Testbench for simulation and verification
* simulation_output.png – Screenshot of simulation results

## Test Cases

| A (Binary) | B (Binary) | Cin | Sum (Binary) | Cout |
| ---------- | ---------- | --- | ------------ | ---- |
| 0101       | 0011       | 0   | 1000         | 0    |
| 0110       | 0100       | 0   | 1010         | 0    |
| 1111       | 0001       | 0   | 0000         | 1    |
| 1001       | 0010       | 0   | 1011         | 0    |

## Result

The 4-bit Ripple Carry Adder was successfully simulated. The outputs obtained during simulation matched the expected binary addition results for all test cases.

## Conclusion

This task demonstrated hierarchical digital design by building a 4-bit adder using multiple 1-bit Full Adders. The simulation verified the correct operation of the Ripple Carry Adder and provided practical experience in Verilog HDL design and testing.
