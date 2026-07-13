# Asynchronous FIFO in Verilog

## Overview
This repository contains the Verilog implementation of an **Asynchronous FIFO (First-In, First-Out)** memory. The design enables reliable data transfer between two independent clock domains using **Gray code pointer synchronization** and **two-stage flip-flop synchronizers** to safely transfer pointer information across clock domains.

## Features
- Independent read and write clocks
- Parameterized FIFO depth and data width
- Gray code pointer synchronization
- Two-stage synchronizers for clock domain crossing
- Full and Empty flag generation
- Functional Verilog testbench

## Parameters
| Parameter | Description | Default |
|----------|-------------|---------|
| DW | Data Width | 8 |
| AW | Address Width | 4 |

## Working
### Write Operation
- Data is written into the FIFO memory on the rising edge of the **write clock (wclk)**.
- The write pointer increments only when the write enable (`w_en`) is asserted and the FIFO is not full.
- The binary write pointer is converted into Gray code before synchronization.

### Read Operation
- Data is read from the FIFO on the rising edge of the **read clock (rclk)**.
- The read pointer increments only when the read enable (`r_en`) is asserted and the FIFO is not empty.
- The binary read pointer is converted into Gray code before synchronization.

### Clock Domain Crossing
- Since the write and read clocks are asynchronous, Gray code pointers are synchronized using two-stage flip-flop synchronizers.
- Gray code ensures that only one bit changes at a time, reducing the risk of metastability during pointer transfer.

### Full and Empty Detection
- **Empty Flag:** Asserted when the synchronized write pointer equals the current read pointer, indicating no data is available to read.
- **Full Flag:** Asserted when the write pointer reaches the next available location while the read pointer has not advanced, preventing overflow.

### Testbench
The testbench verifies the FIFO by:
1. Applying reset.
2. Writing four data values into the FIFO.
3. Reading the stored values using a different clock.
4. Verifying correct FIFO operation under asynchronous clock conditions.

## Applications
- Clock Domain Crossing (CDC)
- FPGA Designs
- ASIC Designs
- High-Speed Data Buffering
- Communication Systems
- Embedded Systems
- Digital Signal Processing
