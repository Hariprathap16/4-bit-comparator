# 4-Bit Comparator Using Verilog HDL

## Description
A 4-bit magnitude comparator is a combinational logic circuit that compares two 4-bit binary inputs (A and B).

It generates three outputs:
- Greater Than (A > B)
- Equal To (A = B)
- Less Than (A < B)

## Inputs
- A [3:0]
- B [3:0]

## Outputs
- Greater
- Equal
- Less

## Verilog HDL
The design is implemented using Verilog HDL with an always block and if-else conditions.

## Testbench
A testbench is used to verify the comparator by applying different input combinations and checking the outputs.

## Expected Results

| A | B | Greater | Equal | Less |
|---|---|---|---|---|
| 1010 | 0101 | 1 | 0 | 0 |
| 0011 | 0110 | 0 | 0 | 1 |
| 0101 | 0101 | 0 | 1 | 0 |

## Tools Used
- Verilog HDL
- ChipXper
- EDA Playground

## Applications
- ALU Design
- Digital Electronics
- Microprocessors
- Embedded Systems

## Conclusion
The 4-bit comparator was successfully designed and verified using Verilog HDL simulation.
