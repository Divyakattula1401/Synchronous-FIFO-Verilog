<img width="1895" height="1078" alt="image" src="https://github.com/user-attachments/assets/0bd3809a-02d7-4d37-97f9-5ac0f49f59ce" /># Synchronous-FIFO-Verilog
Design and verification of a 4-bit width ,4-depth Synchronous FIFO(First In First Out) using Verilog HDL. Implements memory storage ,read/write pointers ,control logic and full/empty status flags.
# Synchronous FIFO Design Using Verilog HDL

## Project Overview
This project implements a 4-bit wide and 4-depth Synchronous FIFO (First In First Out) using Verilog HDL.

A FIFO is a sequential storage circuit that follows the First In First Out principle, where the first data written into the memory is the first data to be read.

## Design Specifications
- FIFO Type: Synchronous FIFO
- Data Width: 4 bits
- FIFO Depth: 4 locations
- Total Storage Capacity: 16 bits
- Clock: Positive Edge Triggered
- Reset: Asynchronous Active-High Reset

## Features
- Independent Read and Write Enable Controls
- Memory-Based Data Storage
- Read Pointer and Write Pointer Management
- FIFO Full and Empty Detection
- Simultaneous Read and Write Operations
- Automatic Pointer Wraparound

## Design Modules
1. `fifo.v` – Main FIFO design.
2. `fifo_tb.v` – Testbench for functional verification.

## Working Principle
The FIFO stores incoming data in memory locations using a write pointer. The read pointer identifies the oldest stored data for retrieval.

The write pointer advances after every successful write, while the read pointer advances after every successful read.

The FIFO uses a counter to track the number of occupied memory locations and generates Full and Empty status signals.

## Simulation
The design can be simulated using Xilinx Vivado.

The testbench verifies:
- Reset operation
- Data write operation
- Data read operation
- FIFO full and empty conditions
- Data ordering

## Expected Output
The data is retrieved in the same order in which it was written.

Example:

Input sequence: `1010 → 1100 → 0110 → 1111`

Output sequence: `1010 → 1100 → 0110 → 1111`

## Tools Used
- Verilog HDL
- Xilinx Vivado
- Behavioral Simulation

## Learning Outcomes
- Understanding FIFO architecture
- Implementing memory-based storage
- Learning read/write pointer operations
- Understanding synchronous sequential circuits
- RTL design and functional verification
