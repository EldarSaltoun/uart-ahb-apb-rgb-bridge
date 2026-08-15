# SystemVerilog UART-to-AHB/APB RGB Image Bridge

**A hardware-verified FPGA bridge that combines a full-duplex UART transport, APB register access, per-channel AHB memory transactions, asynchronous clock-domain crossing, and RGB image storage on a Digilent Nexys A7-100T.**

`SystemVerilog` | `FPGA RTL` | `UART` | `AMBA AHB/APB` | `CDC` | `SRAM/BRAM` | `Verilator` | `Vivado` | `Python`

## Project at a glance

| Area | Implemented and verified |
| --- | --- |
| Host link | 8 Mbaud, 8 data bits, runtime odd/even parity, 1 stop bit, hardware RTS/CTS |
| Control path | Framed UART commands translated into APB register reads and writes |
| Image path | Three parallel 32-bit AHB single-transfer channels for red, green, and blue |
| Storage | Three 16K x 32-bit SRAM banks, 192 KiB total, storing one 256 x 256 RGB image |
| Clock domains | 280 MHz UART/MMCM domain and 100 MHz AHB/SRAM domain |
| CDC | Six Gray-pointer asynchronous FIFOs, 2-FF synchronizers, and per-domain reset release |
| RTL verification | 11/11 self-checking tests passed with directed, negative, error-injection, and constrained-random stimulus |
| Board validation | Full 256 x 256 image write/read loopback passed with 0 framing errors and 0 readback mismatches |
| FPGA implementation | Vivado 2025.2 routed design meets timing: setup WNS +0.141 ns, hold WHS +0.052 ns |

<p align="center">
  <img src="docs/images/architecture-dataflow.png" alt="Complete UART-to-AHB/APB RGB bridge architecture" width="100%">
</p>

_Figure 1 - Complete data path from the UART pins through command decoding, APB register files, asynchronous FIFOs, per-channel AHB interfaces, and RGB SRAM._

## What this project demonstrates

- **RTL architecture:** decomposition into PHY, MAC, parser/classifier, sequencer, bus, register-file, CDC, memory, and infrastructure layers.
- **Protocol implementation:** full-duplex UART with parity and flow control, APB SETUP/ACCESS sequencing, and classic two-phase AHB single transfers.
- **Multi-clock design:** safe data transfer between independently clocked 280 MHz and 100 MHz domains using asynchronous FIFOs and explicit synchronizers.
- **Memory-system design:** three inferred dual-port SRAM banks, pixel packing, per-channel addressing, buffering, and read/write orchestration.
- **Verification engineering:** reusable class-based SystemVerilog driver, monitor, transaction, and checker components without a UVM dependency.
- **Failure-path design:** injected PHY, MAC, and classifier faults, `{E}` resend/recovery behavior, saturating error counters, and read-to-clear register semantics.
- **Hardware/software co-design:** a Python host utility that configures the board, converts PNG images, streams traffic, and validates complete readback.
- **FPGA closure:** synthesis, place-and-route, clock constraints, BRAM inference, and positive setup/hold slack on the target device.

## System architecture

### Receive and write path

```text
PC UART TX
   -> RX PHY (16x oversampling, parity/framing checks)
   -> RX MAC (frame assembly)
   -> parser and classifier
   -> central sequencer
      -> APB master -> IMG/UART/FIFO register files
      -> RX async FIFO x3 -> AHB master x3 -> AHB slave x3 -> RGB SRAM x3
```

### Read and transmit path

```text
RGB SRAM x3
   -> AHB slave x3 -> AHB master x3
   -> TX async FIFO x3
   -> consumer -> composer -> reply/resend arbiter
   -> TX MAC -> TX PHY
   -> PC UART RX
```

### Clocking and reset strategy

| Domain | Frequency | Main logic |
| --- | ---: | --- |
| UART/MMCM | 280 MHz | UART RX/TX, parser/classifier, sequencer control, APB and register files |
| Baud sampling enable | 8 MHz TX / 128 MHz RX tick rate | Fractional timing generators provide baud and 16x sampling enables |
| System/AHB | 100 MHz | AHB masters/slaves, SRAM ports, and the memory side of the asynchronous FIFOs |

Reset asserts asynchronously from the board reset/MMCM-lock condition and deasserts through separate two-stage synchronizers in each physical clock domain. Quasi-static controls use 2-FF synchronization; image data uses Gray-coded asynchronous FIFOs with full, empty, almost-full, almost-empty, overflow, and underflow status.

<p align="center">
  <img src="docs/images/fsm-system-sequencer.png" alt="Central image and register sequencer state machine" width="100%">
</p>

_Figure 2 - The central sequencer coordinates APB commands, image-session setup, FIFO reset settling, write bursts, qualified read bursts, and completion._

## Bus and memory architecture

| Block | Function | Protocol behavior |
| --- | --- | --- |
| APB master MAC/PHY | Converts decoded UART register commands | Drives SETUP then ACCESS; captures read data only after a completed transfer |
| APB interconnect | Selects one register block | Routes image, UART, or FIFO RGF requests and multiplexes `PRDATA/PREADY` |
| AHB master PHY x3 | Issues one transfer per color channel | `HTRANS=NONSEQ`, `HBURST=SINGLE`, `HSIZE=32-bit`; holds control/data through wait states |
| AHB slave x3 | Adapts AHB to SRAM | Zero-wait response, address-phase capture, pixel-stride to word-address conversion |
| SRAM x3 | Stores RGB planes | 16,384 x 32 bits per channel; inferred as 48 `RAMB36E1` primitives total |
| Async FIFO x6 | Buffers RX and TX image streams | 16 x 32 bits, first-word fall-through, Gray-pointer CDC, sticky fault flags |

Four adjacent pixels are packed into each 32-bit channel word as `{P0, P1, P2, P3}`, with the first pixel in bits `[31:24]`. One 256 x 256 image therefore contains 16,384 words per color channel.

<p align="center">
  <img src="docs/images/verification-ahb-sram-write.png" alt="Verified AHB single transfer into SRAM" width="100%">
</p>

_Figure 3 - A verified write transaction showing the FIFO pop, MAC request, AHB address/data phases, slave write enable, and SRAM update._

## Verification strategy and results

The verification environment is class-based SystemVerilog and deliberately self-contained: `Transaction`, `Driver`, `Monitor`, and `Checker` communicate through mailboxes and a virtual interface. `tb_top` adds register and image reference models, SRAM backdoor checks, timeout protection, negative checks, event spies, and deterministic pass/fail reporting.

### Test matrix

| Test | Scope |
| --- | --- |
| T00 | Reset behavior, UART idle level, and CTS readiness |
| T01 | Reset values across all image, UART, and FIFO registers |
| T02 | Register reads/writes, clipping, back-to-back traffic, RO and unmapped accesses |
| T03 | Silent rejection of an image read when no valid image is stored |
| T04 | Image write burst, status/monitor behavior, SRAM contents, and FIFO health |
| T05 | Byte-exact image read burst against the reference image |
| T06 | PHY parity/framing, MAC structure, and classifier error injection with recovery |
| T07 | Image overwrite, mid-burst illegal frame, resend, and second-session readback |
| T08 | Runtime odd/even parity switching and deliberate parity violation |
| T09 | TX flow-control pause and lossless resume using PC RTS# |
| T10 | Constrained-random register operations with periodic illegal frames |

### Reference simulation results

| Metric | Result |
| --- | ---: |
| Tests | **11 passed / 11 executed** |
| Scoreboard and UART-line errors | **0** |
| Register writes / checked reads | 21 / 64 |
| Image write / read sessions | 2 / 3 |
| Payload replies checked | 48 |
| Injected errors / resend replies | 11 / 11 |
| SRAM words verified | 96 |
| Constrained-random operations | 16 |
| Flow-control pause windows | 1 |

The checked reference transcript is available at [`verification/results/reference_tb_sim.log`](verification/results/reference_tb_sim.log), with the full scenario descriptions in [`verification/testbench/tb_features.txt`](verification/testbench/tb_features.txt).

<p align="center">
  <img src="docs/images/verification-uart-rx-pipeline.png" alt="UART RX pipeline verification waveform" width="100%">
</p>

_Figure 4 - RX PHY sampling, MAC frame assembly, parser classification, decoded addresses, and message handoff across consecutive register reads._

<p align="center">
  <img src="docs/images/verification-image-burst-read.png" alt="Image burst-read verification waveform" width="100%">
</p>

_Figure 5 - Image readback through the sequencer, TX FIFO, consumer, composer, and transmit-message arbiter._

<p align="center">
  <img src="docs/images/verification-error-recovery.png" alt="UART error injection and resend recovery waveform" width="100%">
</p>

_Figure 6 - Distinct PHY, MAC, and classifier errors; resend-message arbitration; counter accumulation; and read-to-clear behavior._

### Verification-driven CDC bug fix

T07 exposed a genuine second-session failure: the first payload of a later image read could contain stale data from the previous session. The read-side FIFO pointer reset immediately, while the synchronized write pointer still temporarily represented the previous fill level.

The fix was made at the sequencer level: image read/write setup states retain the grant and wait 16 enable ticks after the FIFO reset before launching a new producer or consumer. This allows the remote reset and re-synchronized Gray pointers to settle. The repeated-session test and the complete 11-test regression pass after the fix. The detailed failure signature, root cause, and fix history are documented in [`tb_features.txt`](verification/testbench/tb_features.txt).

## Physical FPGA validation

The Python host utility was exercised against a programmed Nexys A7-100T over the board's FTDI UART interface.

| Hardware check | Measured result |
| --- | ---: |
| IMG/UART/FIFO checker-register tests | PASS |
| UART error register R0C behavior | PASS |
| Image size | 256 x 256 RGB |
| Payload messages per direction | 16,384 |
| UART bytes per direction | 262,144 |
| Image write time | 0.355 s |
| Image read capture time | 0.365 s |
| Readback framing errors | **0 / 16,384** |
| Readback mismatches | **0 / 16,384** |

The sanitized board transcript is preserved at [`verification/results/reference_fpga_bringup.txt`](verification/results/reference_fpga_bringup.txt).

## FPGA implementation results

Target: **Digilent Nexys A7-100T**, AMD/Xilinx part `xc7a100tcsg324-1`, built with **Vivado 2025.2**.

| Implementation metric | Result |
| --- | ---: |
| Setup WNS / TNS | **+0.141 ns / 0.000 ns** |
| Hold WHS / THS | **+0.052 ns / 0.000 ns** |
| Failing setup / hold endpoints | **0 / 0** |
| Timing status | **All user-specified constraints met** |
| LUT primitives in synthesis cell report | 996 |
| Flip-flop primitives in synthesis cell report | 1,350 |
| Block RAM | 48 x `RAMB36E1` |

The original [`synthesis`](docs/implementation/synthesis_report.txt), [`implementation`](docs/implementation/implementation_report.txt), and [`timing`](docs/implementation/timing_report.txt) reports are included for review.

## Quick start

### Run the RTL regression

Prerequisites:

- Verilator 5.x
- GNU Make and a C++ compiler
- zlib and LZ4 development libraries for FST tracing
- Linux, macOS, or WSL

```bash
make
make simulate
```

The default `SIM_SMALL_IMAGE` run uses an 8 x 8 RGB image and produces `tb_sim.log` plus `dump.fst`.

```bash
make clean
```

### Run the Python host utility

Prerequisites: Python 3.10+, Pillow, and pyserial.

```bash
python -m venv .venv
python -m pip install -r requirements.txt
```

Place exactly one 256 x 256 PNG beside `tools/pc2fpga.py`, then verify conversion and message packing without hardware:

```bash
python tools/pc2fpga.py --dry-run
```

Run against a programmed board:

```bash
python tools/pc2fpga.py                 # auto-detect FTDI/Digilent serial port
python tools/pc2fpga.py --port COM11    # explicit Windows port
python tools/pc2fpga.py --skip-image    # register checks only
```

### Build for the Nexys A7-100T

1. Create a Vivado project for `xc7a100tcsg324-1`.
2. Add all files under `rtl/` and set `chiptop` as the synthesis top.
3. Add `constraints/Nexys-A7-100T-Master.xdc`.
4. Run synthesis, implementation, timing analysis, and bitstream generation.
5. Program the board and run `tools/pc2fpga.py` for register and image-loopback validation.

## UART application protocol

All frames begin with `0x7B` (`{`) and end with `0x7D` (`}`). Commas are literal `0x2C` bytes. Symbols below represent binary bytes in wire order.

| Transaction | Bytes on the wire |
| --- | --- |
| Register write | `{ W A2 A1 A0 , V 0 DH1 DH0 , V 0 DL1 DL0 }` |
| Register read | `{ R A2 A1 A0 }` |
| Register reply | `{ R A2 A1 A0 , V 0 DH1 DH0 , V 0 DL1 DL0 }` |
| Image write header | `{ I 0 0 0 , H H2 H1 H0 , W W2 W1 W0 }` |
| Image read request | `{ R 0 0 0 , H H2 H1 H0 , W W2 W1 W0 }` |
| Four-pixel RGB payload | `{ R0 G0 B0 R1 , G1 B1 R2 G2 , B2 R3 G3 B3 }` |
| Resend request | `{ E 0 0 0 }` |

## Register map

The UART command byte `A2` selects a BAR; `{A1,A0}` supplies the 16-bit APB byte offset.

| A2 | Block | Offset | Register | Access | Description |
| --- | --- | --- | --- | --- | --- |
| `0x04` | Image RGF | `0x0000` | `IMG_STATUS` | RO | Ready flag and stored dimensions |
| `0x04` | Image RGF | `0x0004` | `IMG_RX_MON` | RO | Write completion, row, and column |
| `0x04` | Image RGF | `0x0008` | `IMG_TX_MON` | RO | Read completion, row, and column |
| `0x04` | Image RGF | `0x000C` | `IMG_CTRL` | RO | Request/grant handshake mirror |
| `0x04` | Image RGF | `0x0010` | `IMG_CHECKER` | RW | 24-bit board-test scratch register |
| `0x08` | UART RGF | `0x0000` | `UART_REG` | R0C | Classifier, MAC, and PHY error counters |
| `0x08` | UART RGF | `0x0004` | `UART_CONFIG` | WO | Runtime parity mode in bit 0 |
| `0x08` | UART RGF | `0x0008` | `UART_CHECKER` | RW | 24-bit board-test scratch register |
| `0x08` | UART RGF | `0x000C` | `CLK_STATUS` | RO | Selected-clock status in bit 0 |
| `0x0C` | FIFO RGF | `0x0000`-`0x0014` | `FIFO_RX/TX_*` | RO | Six FIFO status/threshold mirrors |
| `0x0C` | FIFO RGF | `0x0018` | `FIFO_CHECKER` | RW | 24-bit board-test scratch register |

The workbooks under [`docs/register-maps`](docs/register-maps) provide field-level views; the RTL remains authoritative.

## RTL organization

| Subsystem | Representative files |
| --- | --- |
| Top, clock, and reset | `chiptop.sv`, `clock_gen.sv`, `glitchless_mux.sv`, `master_reset_sync.sv` |
| UART receive | `uart_rx.sv`, `rx_phy.sv`, `rx_phy_fsm.sv`, `rx_mac.sv`, `rx_mac_fsm.sv` |
| Decode and recovery | `parser.sv`, `classifier.sv`, `bar.sv`, `rx_resend_ctrl.sv` |
| Image sequencing | `sequencer_top.sv`, `seq_top_fsm.sv`, `rx_sequencer.sv`, `tx_sequencer.sv` |
| AHB | `ahb_master_phy.sv`, `rx_ahb_master_mac.sv`, `tx_ahb_master_mac.sv`, `ahb_slave.sv` |
| APB | `apb_master.sv`, `apb_master_mac.sv`, `apb_master_phy.sv`, `apb_interconnect.sv`, `apb_slave_envelope.sv` |
| Storage and CDC | `sram.sv`, `async_fifo.sv`, `fifo_mem.sv`, `fifo_ptr.sv`, `bus_sync_2ff.sv` |
| Register files | `img_rgf.sv`, `uart_rgf.sv`, `fifo_rgf.sv` |
| UART transmit | `composer.sv`, `tx_msg_arbiter.sv`, `tx_mac.sv`, `tx_phy.sv` |

## Repository layout

```text
.
|-- rtl/                         Synthesizable SystemVerilog RTL
|-- constraints/                 Nexys A7 pin and timing constraints
|-- verification/
|   |-- testbench/               Interface, classes, top, models, and vectors
|   `-- results/                 Reference simulation and board results
|-- tools/pc2fpga.py             Python UART and image-loopback utility
|-- docs/
|   |-- images/                  README architecture and waveform images
|   |-- diagrams/                Editable dataflow and FSM diagrams
|   |-- register-maps/           Image, UART, and FIFO register workbooks
|   |-- verification/waveforms/  Full waveform screenshot set
|   `-- implementation/          Vivado synthesis, implementation, and timing reports
|-- Makefile                     Verilator build and simulation targets
`-- requirements.txt             Python dependencies
```

Synthesis top: `chiptop`  
Simulation top: `tb_top`

## Design scope

- AHB traffic is intentionally implemented as independent `SINGLE` transfers rather than an AMBA incrementing burst.
- The board build targets the Nexys A7-100T and uses Xilinx clocking primitives; the protocol and datapath RTL is otherwise organized into reusable modules.
- The included fast regression uses an 8 x 8 image, while physical-board validation covers the complete 256 x 256 configuration.
- Generated simulator output, Python image products, and Vivado project state are excluded through `.gitignore`; reproducible source inputs and reference results are retained.

## License

No open-source license has been selected for this repository. Add an appropriate license before permitting reuse, modification, or redistribution.
