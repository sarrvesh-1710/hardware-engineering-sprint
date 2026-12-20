# Hardware Engineering Sprint

I am following a 30-day hardware engineering sprint to rebuild my Verilog fundamentals and develop practical RTL design and verification skills. My focus is ASIC design, with digital hardware and FPGA engineering as related interests.

**Sprint:** December 20, 2026 – January 18, 2027

## Goals

- Write and verify combinational and sequential logic in Verilog.
- Build an independent 8-bit ALU, synchronous FIFO, UART transmitter, and round-robin arbiter.
- Learn synthesis, timing analysis, clock-domain crossing, and pipelining.
- Document each project with a brief specification, RTL, test results, and waveform evidence.
- Practice explaining design trade-offs and debugging decisions for hardware engineering interviews.

## Project roadmap

| Folder | Topic | Planned work |
| --- | --- | --- |
| `m01/` | Verilog basics | Gates, multiplexer, counter, syntax notes |
| `m02/` | Combinational logic | Gates, adders, muxes |
| `m03/` | Sequential logic | Flip-flops, shift registers, resets, clock divider |
| `m04/` | ALU design | 8-bit specification and RTL |
| `m05/` | ALU verification | Self-checking testbench, edge cases, debug notes |
| `m06/` | ALU release | Test documentation and waveforms |
| `a1/` | FIFO | Pointer logic, full/empty detection, tests |
| `a2/` | UART transmitter | Baud timing, FSM, serial frame verification |
| `a3/` | Synthesis and timing | Yosys netlists and OpenSTA reports |
| `a4/` | CDC | Two-flop synchronizer, Gray code, async FIFO architecture |
| `a5/` | Arbiter and pipelining | Fair arbitration and timing/latency comparison |
| `f01/` | Interview practice | Coding exercises and technical explanations |
| `f02/` | Project narratives | Design decisions, debugging, results |
| `f03/` | Application preparation | Portfolio and application planning |

## Workflow

For each design module, I will write a short specification, implement the RTL, create meaningful tests with expected results, and document what I learned. Code and results will be added as each exercise is completed.

## Learning resources

- [Hardware Engineering Sprint](https://contentwithcaleb.notion.site/Road-to-Hardware-Engineer-30-Day-Sprint-Dec-2-31-425c717e504b81e7a4c7d874cc8cc527)
- [EDA Playground](https://www.edaplayground.com/)
- [HDLBits](https://hdlbits.01xz.net/wiki/Main_Page)

This is my independent learning repository inspired by Caleb's hardware sprint. The planned modules are under development.

