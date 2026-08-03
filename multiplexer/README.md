# 2:1 Multiplexer using Verilog

## Description
This project implements a **2:1 Multiplexer (MUX)** using Verilog HDL.

### Logic
- If `Sel = 0`, Output `Y = A`
- If `Sel = 1`, Output `Y = B`

## Files
- mux2to1.v       -> Verilog design
- mux2to1_tb.v    -> Testbench
- output.png      -> Simulation output (optional)

## Truth Table

| A | B | Sel | Y |
|---|---|-----|---|
| 0 | 1 | 0 | 0 |
| 0 | 1 | 1 | 1 |
| 1 | 0 | 0 | 1 |
| 1 | 0 | 1 | 0 |

## Simulation Output

A B Sel | Y
-----------
0 1  0  | 0
0 1  1  | 1
1 0  0  | 1
1 0  1  | 0

## Tools Used
- Verilog HDL
- ModelSim / Vivado Simulator / Icarus Verilog