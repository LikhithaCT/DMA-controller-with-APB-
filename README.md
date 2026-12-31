# APB-Based DMA Controller (`dma_top`)

RTL design, verification, and synthesis of an **APB-based Direct Memory Access (DMA) Controller IP** in Verilog HDL. The design handles memory-to-memory and peripheral data transfers via an APB slave register interface, control FSM, data FIFO, address generation, and interrupt signaling, targeting a **90nm** standard cell library (`slow.lib`) at **100 MHz**.

---

## Features & Architecture

* **APB Slave Interface (`apb_slave_interface`)**: Configures control, status, source/destination addresses, and transfer parameters.
* **Register Bank & Mode Controller**: Stores DMA configuration registers and controls operating modes.
* **Control FSM (`dma_ctrl_fsm`)**: Manages burst counts, transfer sequencing, and completion signaling.
* **Address Generator (`dma_addr_gen`)**: Generates source and destination addresses during transfers.
* **Transfer Counter (`dma_xfer_counter`)**: Tracks remaining words/bursts per DMA transaction.
* **Data FIFO (`dma_fifo`)**: Buffers data between read and write interfaces.
* **Memory & Peripheral Interfaces (`dma_mem_rd_if`, `dma_mem_wr_if`)**: Handles memory read/write and peripheral write handshakes.
* **Interrupt Logic (`dma_irq_logic`)**: Generates interrupt requests upon completion or status events.

---

## Repository Structure

```text
DMA-controller-with-APB/
├── README.md
├── .gitignore
├── rtl/                       # Verilog RTL source files (dma_top and submodules)
├── tb/                        # Verilog / SystemVerilog testbenches
├── constraints/               # SDC timing constraints (100 MHz / 10 ns period)
└── synthesis/                 # Cadence Genus netlist and timing reports
```

---

## Tools Used

* **HDL**: Verilog / SystemVerilog
* **Simulation & Verification**: Cadence Xcelium (`xrun`)
* **Synthesis**: Cadence Genus (`21.14-s082_1`)
* **Technology Library**: 90nm standard cell library (`slow` operating conditions)

---

## Synthesis & Timing Results

| Parameter | Value |
| :--- | :--- |
| **Target Tool** | Cadence Genus `21.14-s082_1` |
| **Top Module** | `dma_top` |
| **Target Clock** | 100 MHz (10 ns period) |
| **Setup / Uncertainty** | 252 ps / 50 ps |
| **Required Time** | 9698 ps |
| **Data Path Delay** | 7534 ps |
| **Worst Negative Slack (WNS)** | **+2164 ps (MET)** |
| **Critical Path** | `u_fsm/burst_cnt_reg[0]/CK` → `u_fsm/burst_cnt_reg[0]/SI` (via 32-bit incrementer `inc_add_116_34`, comparator `gte_116_43`, and `group_end` logic) |

---

## How to Run Simulation (Cadence Xcelium)

```bash
# Compile and launch GUI with read/write/connectivity access
xrun -gui -access +rwc rtl/*.v tb/*.v
```

---

## Planned Improvements / Verification Notes

* **Datapath Connectivity Review**: Audit `mem_rd_data`, `current_src_addr`, `current_dst_addr`, and `fifo_rdata` connections to `u_rd` and `u_wr` in `dma_top` where `UNCONNECTED` / `UNCONNECTED_HIER_Z` nets appeared in the post-synthesis netlist.
* **Timing Optimization**: Buffer high-fanout gates (`g2820` `NOR2XL`, fanout 17; `g2818` `CLKINVX1`, fanout 16) on the `burst_cnt` path to improve frequency headroom above 100 MHz.
