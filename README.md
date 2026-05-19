# ASIC SPI CDC SRAM Wrapper

Experimental SPI ingress/egress subsystem for ASIC projects.

This repository contains a full-duplex SPI Mode 0 control wrapper that crosses between an externally supplied SPI clock domain and an internal chip clock domain using a small register-based CDC FIFO, then buffers traffic through SRAM-macro-backed FIFOs. The design was originally developed during the [`microTheia`](https://github.com/dolphin-530/microTheia) ASIC project as an alternative SPI/control path.

This subsystem was **not used in the final microTheia tapeout path** because it uses the SCLK signal as a true clock, and thus would necessitate characterizing a second clock tree, a challenge we decided to avoid for our first tapeout. It is preserved here as a standalone design exploration and verification artifact for SPI streaming, CDC, SRAM-backed buffering, and ASIC-oriented interface design.

## Design Goals

The main goal of this subsystem was to explore a robust ASIC-friendly SPI interface with:

- SPI Mode 0 serial input/output
- full-duplex 32-bit word transfers
- separate external SPI clock and internal chip clock domains
- register-based CDC between the two clock domains
- SRAM-macro-backed buffering after CDC
- ready/valid-style chip-side interfaces
- overflow/debug visibility for both ingress and egress paths
- cocotb verification of directed protocol edge cases

Conceptually, the system is:

```text
MOSI / SCLK / CS
        |
        v
+----------------+
|  SPI bit pack  |
|  / unpack      |
+----------------+
        |
        v
+------------------------+
| register-based CDC FIFO|
+------------------------+
        |
        v
+------------------------+
| SRAM-backed FIFO       |
| using GF180 wrapper    |
+------------------------+
        |
        v
chip_in / chip_in_valid


chip_out / chip_out_valid
        |
        v
+------------------------+
| SRAM-backed FIFO       |
| using GF180 wrapper    |
+------------------------+
        |
        v
+------------------------+
| register-based CDC FIFO|
+------------------------+
        |
        v
+----------------+
| SPI output     |
| staging/shift  |
+----------------+
        |
        v
MISO
```

## Repository Structure

```text
.
├── cocotb/
│   └── spi_control_tb.py
└── src/
    ├── bin2gray.sv
    ├── counter.sv
    ├── delaybuffer.sv
    ├── fifo_1r1w_cdc.sv
    ├── gf180_sram_1r1w.sv
    ├── gray2bin.sv
    ├── input_fifo.sv
    ├── ram_1r1w_sync.sv
    ├── reg_cdc_sram_buffer.sv
    └── spi_control.sv
```

## Main Modules

### `spi_control.sv`

Top-level SPI wrapper.

Responsibilities:

- Implements SPI Mode 0 behavior.
- Packs incoming MOSI bits into `DATA_WIDTH`-bit words.
- Shifts outgoing chip words onto MISO.
- Handles active-low chip select.
- Bridges SPI-side traffic into the chip clock domain.
- Bridges chip-side output traffic back into the SPI clock domain.
- Provides overflow/debug indicators for CDC and SRAM-buffer stages.

Default parameters:

```systemverilog
parameter DATA_WIDTH    = 32;
parameter REG_FIFO_LOG2 = 6;
parameter FIFO_DEPTH    = 256;
```

### `reg_cdc_sram_buffer.sv`

Combines two buffering stages:

1. a small register-based CDC FIFO, and
2. a larger SRAM-backed FIFO in the destination clock domain.

This was intended to keep the actual asynchronous crossing small while still allowing deeper buffering using SRAM macros after the data enters the destination clock domain.

### `fifo_1r1w_cdc.sv`

Asynchronous 1-read / 1-write FIFO using Gray-coded pointer transfer between clock domains.

This module provides the register-based CDC layer used by `reg_cdc_sram_buffer`.

### `input_fifo.sv`

Single-clock FIFO backed by the GF180 SRAM wrapper.

It includes:

- ready/valid input and output handshaking,
- output-register bypass behavior for low-latency empty-tail cases,
- SRAM-backed tail storage,
- simple debug visibility.

### `gf180_sram_1r1w.sv`

GF180MCU-oriented synchronous SRAM wrapper.

The wrapper supports:

- byte-wide macro tiling,
- depth selection across available GF180 SRAM macro depths,
- multiple banks for larger depths,
- one-cycle synchronous read latency,
- behavioral simulation replacement under non-synthesis builds,
- synthesis-time instantiation of GF180 SRAM macros.

## Interfaces

### SPI-side interface

```systemverilog
input  logic SCLK;
input  logic MOSI;
input  logic CS;     // active low
output logic MISO;
```

The SPI side assumes Mode 0 behavior:

- data is sampled on the rising edge of `SCLK`,
- data is shifted/launched on the falling edge of `SCLK`,
- `CS = 0` indicates an active transaction.

### Chip-side input path

```systemverilog
output logic [DATA_WIDTH-1:0] chip_in;
output logic                  chip_in_valid;
```

`chip_in` contains words received from MOSI after they have been packed, crossed into the chip clock domain, and drained through the SRAM-backed buffer.

### Chip-side output path

```systemverilog
input  logic [DATA_WIDTH-1:0] chip_out;
input  logic                  chip_out_valid;
output logic                  chip_out_ready_o;
```

The chip can enqueue words for transmission on MISO using `chip_out` and `chip_out_valid`. The wrapper indicates backpressure with `chip_out_ready_o`.

### Debug and overflow outputs

```systemverilog
output logic       in_ovfl;
output logic       out_ovfl;
output logic       sram_in_ovfl;
output logic       sram_out_ovfl;
output logic [3:0] sram_in_fifo_dbg;
output logic [3:0] sram_out_fifo_dbg;
```

These signals expose register-CDC and SRAM-buffer overflow conditions, along with compact FIFO debug information.

## Verification

The included cocotb testbench, `cocotb/spi_control_tb.py`, exercises the top-level `spi_control` module with directed full-duplex scenarios.

Covered cases include:

- basic full-duplex transfer,
- multiple back-to-back directed transfers,
- all-zero, all-one, alternating, and edge-bit patterns,
- arbitrary mixed-value transfers,
- partial transaction abort with early `CS` deassertion,
- minimal-idle back-to-back transactions,
- no-TX-data available behavior,
- queued multiword streaming under one continuous `CS`-low transaction,
- push-to-last-MISO-bit latency measurement,
- RX-side stress / overflow behavior while draining.

The testbench uses separate SPI and chip clocks to exercise the CDC path.

Current default testbench timing:

```python
SPI_PERIOD_NS  = 20  # 50 MHz SPI clock
CHIP_PERIOD_NS = 40  # 25 MHz chip clock
DATA_WIDTH     = 32
```

## Running Simulation

This repository currently contains the RTL and cocotb testbench. Depending on your local setup, you may need to add or adapt a cocotb `Makefile` before running the test.

A typical cocotb/Icarus setup would use:

```makefile
TOPLEVEL_LANG = verilog
SIM = icarus
TOPLEVEL = spi_control
MODULE = spi_control_tb

VERILOG_SOURCES += $(PWD)/../src/bin2gray.sv
VERILOG_SOURCES += $(PWD)/../src/gray2bin.sv
VERILOG_SOURCES += $(PWD)/../src/counter.sv
VERILOG_SOURCES += $(PWD)/../src/delaybuffer.sv
VERILOG_SOURCES += $(PWD)/../src/ram_1r1w_sync.sv
VERILOG_SOURCES += $(PWD)/../src/gf180_sram_1r1w.sv
VERILOG_SOURCES += $(PWD)/../src/input_fifo.sv
VERILOG_SOURCES += $(PWD)/../src/fifo_1r1w_cdc.sv
VERILOG_SOURCES += $(PWD)/../src/reg_cdc_sram_buffer.sv
VERILOG_SOURCES += $(PWD)/../src/spi_control.sv

include $(shell cocotb-config --makefiles)/Makefile.sim
```

Then run:

```bash
cd cocotb
make
```

Note: the current testbench imports a local `util.test_logging` helper. If this repository is used standalone, either provide that helper or replace `@logged_test()` with `@cocotb.test()`.

## Relationship to microTheia

This subsystem was developed during the architecture exploration phase of [`microTheia`](https://github.com/dolphin-530/microTheia), an event-camera gesture-classification ASIC project targeting GF180MCU.

The final microTheia chip moved toward a simpler SPI/control path to reduce integration and bring-up risk. This repository preserves the earlier SPI + CDC + SRAM-buffer design because it remains useful as a standalone example of:

- SPI protocol handling,
- clock-domain crossing design,
- SRAM-backed FIFO construction,
- GF180 SRAM macro wrapping,
- cocotb-based interface verification,
- and ASIC architecture tradeoff exploration.

## Status

Experimental / archived design exploration.

This code is intended to document and preserve a serious design path that was evaluated during ASIC development. It should be reviewed and re-verified before reuse in a production ASIC flow.

Known cleanup items:

- add a standalone cocotb Makefile,
- include or remove the external `util.test_logging` dependency,
- add a top-level `LICENSE` file matching the SPDX headers,
- optionally reformat long SystemVerilog lines for easier review.

## License

Source files in this repository currently use the SPDX identifier:

```text
SPDX-License-Identifier: Apache-2.0
```
