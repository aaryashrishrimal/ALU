# ALU
Simulated parameterized ALU model and implemented its 4 bit version on Spartan-7 FPGA

Parameterized ALU
A parameterized Arithmetic Logic Unit (ALU) designed in Verilog HDL, verified through simulation, and implemented on a Spartan-7 FPGA using Vivado.

Project Overview
This project implements a 4-bit ALU supporting arithmetic, logical, and rotate operations. It also generates status flags and identifies invalid opcodes.
The design is verified using a testbench with a golden-model reference, then implemented on a Spartan-7 FPGA.

Features
Parameterized datapath width
Arithmetic, logical, and rotate operations
Status-flag generation
Invalid-opcode detection
Testbench-based functional verification
FPGA implementation using Vivado

Repository Structure
ALU/
├── RTL/
│   └── ALU design source files
├── Testbench/
│   └── ALU testbench
├── FPGA Implementation/
│   ├── FPGA implementation source files
│   └── Implementation results
└── README.md

Tools and Technologies -
/nVerilog HDL
/nVivado Design Suite
/nModelSim
/nSpartan-7 FPGA
