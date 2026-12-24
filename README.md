# AXI DMA High-Speed Datapath

We're building a high-speed DMA-based SoC data path using AXI Interconnect to move data efficiently between DDR3 memory and Ethernet on a **Zynq-7000 FPGA**.

> **Status:** Work in progress — we have the initial code written and are actively working on finishing, integrating, and testing the full design.

## What This Project Is About
Moving large amounts of data through the CPU slows everything down. In this project, we're offloading that work to a DMA engine over the AXI bus so DDR3 memory and the high-speed Ethernet interface can talk directly with much less overhead.

## System Architecture
![System Architecture Block Diagram](block_diagram.png)

Here's how the main pieces fit together:
- **RJ45 + PHY (RGMII, MDIO):** External physical Ethernet interface.
- **Ethernet MAC (Custom RTL):** Handles packet framing/deframing and connects the PHY to the DMA engine.
- **AXI DMA (S2MM + MM2S):** Moves packet data directly between the Ethernet MAC and DDR3 memory.
- **DDR3:** Main packet memory buffer.
- **MicroBlaze + BRAM + MDM:** Soft-core control CPU with local memory and debug module.
- **AXI4-Lite Interconnect:** Register and control bus connecting MicroBlaze to the Ethernet MAC, AXI DMA, UART, and AXI INTC.
- **UART & AXI INTC:** Serial debug/logging and interrupt controller peripherals.

## Detailed Block Diagrams

### AXI DMA (RX / S2MM Focus)
![AXI DMA Block Diagram](DMA.png)

- **AXI4-Lite Control Registers (configured by MicroBlaze):**
  - `CFG_DST_ADDR` (32-bit) & `CFG_LENGTH` (32-bit) for setting the destination address and transfer size.
  - `CONTROL` (`START`), `STATUS` (`BUSY / DONE / ERROR`), and `ACTUAL_LENGTH` (32-bit) for managing and monitoring transfers.
- **S2MM Channel (RX DMA: MAC to DDR):**
  - **RX Stream Input:** Pulls `TDATA[31:0]`, `TKEEP[3:0]`, `TVALID/TREADY`, and `TLAST` straight from the MAC RX FIFO.
  - **1-Beat Holding Register:** Buffers `DATA_REG`, `KEEP_REG`, `LAST_REG`, and `DATA_REG_FULL`.
  - **AXI Write Datapath:** Drives the AXI `AW`, `W` (write data), and `B` (response) channels into DDR3.
  - **Control FSM:** Steps through `IDLE` → `PREPARE` → `PLAN_BURST` → `SEND_AW` → `SEND_W` → `WAIT_B` → `CHECK` → `DONE / ERROR`.
  - **Address / Counter Datapath:** Tracks `DST_ADDR_REG`, `BYTES_REMAINING_REG`, `ACTUAL_LENGTH_REG`, burst counters, and address incrementer logic.

### Custom Ethernet MAC
![Custom Ethernet MAC Block Diagram](Mac.png)

- **RX Path (PHY to DMA):** `RGMII RX (DDR input)` → `Preamble / SFD detect` → `Filter (length check)` → `CRC32 error detect` → `RX buffer (4 KB FIFO)`.
- **TX Path (DMA to PHY):** `TX buffer (1–2 KB FIFO)` → `Pad to 64 B (if req)` → `CRC32 FCS gen` → `Preamble / SFD insert` → `RGMII TX (DDR output)`.
- **Side Bus & Control:** Clocks and resets, `MDIO + reset` for PHY control, MAC & link status registers, RX/TX statistics counters, and IRQ logic.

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
- **Protocols:** AXI4, AXI4-Stream, AXI4-Lite, RGMII, MDIO, Ethernet

## How to Get It Running
1. Clone the repo:
   ```bash
   git clone [https://github.com/jigyasa-mistry/axi-dma-highspeed-datapath.git](https://github.com/jigyasa-mistry/axi-dma-highspeed-datapath.git)
   cd axi-dma-highspeed-datapathighspeed-datapath.git](https://github.com/jigyasa-mistry/axi-dma-highspeed-datapath.git)
   cd axi-dma-highspeed-datapath
