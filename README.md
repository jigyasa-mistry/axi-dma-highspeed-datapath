# AXI DMA High-Speed Datapath

We're building a high-speed DMA-based SoC data path using AXI Interconnect to move data efficiently between DDR memory and Ethernet on a **Zynq-7000 FPGA**.

> **Status:** Work in progress — we have the initial code written and are actively working on finishing and testing the full design.

## What This Project Is About
Moving large amounts of data through the CPU slows everything down. In this project, we're offloading that work to a DMA engine over the AXI bus so DDR memory and the high-speed Ethernet interface can talk directly with much less overhead.

## What We're Building
- **DMA Engine (MM2S / S2MM):** Handles Memory-Mapped to Stream and Stream to Memory-Mapped transfers.
- **AXI-Lite Control:** Simple register interface to configure addresses, transfer length, and control/status signals.
- **AXI Interconnect:** Connects the DMA engine to the DDR memory controller for burst transfers.
- **Data Buffering (FIFO):** Helps handle backpressure and smooth out data flow toward the Ethernet side.
- **Testbenches:** To verify data integrity, `VALID`/`READY` handshaking, and edge cases in simulation.

## Current Progress
- [x] Architecture planning and specs
- [x] Repo setup for team collaboration
- [x] Initial RTL / code development (ongoing)
- [ ] Complete remaining modules & integration
- [ ] Full simulation and waveform verification
- [ ] Testing and benchmarking on the Zynq-7000 board

## Tools & Platform
- **Board / FPGA:** Xilinx Zynq-7000
- **Languages:** Verilog / SystemVerilog 
- **Tools:** Xilinx Vivado
- **Protocols:** AXI4, AXI4-Stream, AXI4-Lite, Ethernet

## How to Get It Running
1. Clone the repo:
   ```bash
   git clone [https://github.com/jigyasa-mistry/axi-dma-highspeed-datapath.git](https://github.com/jigyasa-mistry/axi-dma-highspeed-datapath.git)
   cd axi-dma-highspeed-datapath
