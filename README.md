# Register Block UVM Testbench

A self-checking UVM testbench for a block of sixteen 8-bit registers,
written in SystemVerilog and run in QuestaSim. I built it to learn the
design verification flow.

**Status:** in progress

## Design under test

`reg_block` has one write enable, one read enable and a 4-bit address.

- A write stores `wdata` at `addr` on the rising clock edge.
- A read puts the stored value on `rdata`, ready to sample on the next edge.
- If both enables are high, the write wins.
- Reset clears `rdata` but not the registers.

## Testbench

```mermaid
flowchart LR
  SEQ[reg_sequence] --> SQR
  subgraph ENV[reg_env]
    subgraph AGT[reg_agent]
      SQR[sequencer] --> DRV[driver]
      MON[monitor] --> COV[coverage]
    end
    MON --> SCB[scoreboard]
  end
  DRV --> IF[reg_if]
  IF --> MON
  IF <--> DUT[reg_block]
```

The scoreboard keeps its own copy of the registers and compares every read
against it. Reads from addresses that were never written are skipped, because
their value is undefined.

## Verification plan

| ID | Feature | Checked by | Status |
|---|---|---|---|
| VP-01 | A write stores data at the right address | Scoreboard | Not run |
| VP-02 | A read returns the last value written | Scoreboard | Not run |
| VP-03 | Reads of unwritten addresses give no false errors | Scoreboard | Not run |
| VP-04 | All 16 addresses, reads and writes | Coverage | Not measured |
| VP-05 | Reset clears `rdata` | - | To do |
| VP-06 | `rdata` holds its value between reads | - | To do |
| VP-07 | Write wins when both enables are high | - | To do |

## Folders

```text
rtl/             Design
tb/              Interface and top module
uvm/agent/       Transaction, driver, monitor, sequencer, coverage
uvm/env/         Scoreboard and environment
uvm/sequences/   Stimulus
uvm/tests/       Tests
scripts/         File lists and Makefile
sim/             Simulation output, not committed
```

## Run it

In the QuestaSim transcript, from the `scripts` folder:

```tcl
vlib ../sim/work
vlog -sv -timescale 1ns/1ps -work ../sim/work -f rtl.f -f tb.f
vsim -voptargs=+acc -onfinish stop -lib ../sim/work tb_top -sv_seed 1 +UVM_TESTNAME=reg_test
run -all
```

A passing run ends with `UVM_ERROR : 0` and `UVM_FATAL : 0`.

`randomize()` and covergroups need a Questa licence that includes
`svverification`.

## Credits

Based on the UVM testbench example from [ChipVerify](https://www.chipverify.com).