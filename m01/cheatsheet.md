# Verilog Cheat Sheet — Day 2

**Mental model:** Verilog describes circuits. Hardware blocks can operate concurrently. Combinational logic responds to inputs; clocked sequential logic stores state.

## 1. Module anatomy and data types

```verilog
module inverter (
    input  wire a,
    output wire y
);
    assign y = ~a;
endmodule
```

| Syntax | Meaning |
| --- | --- |
| `module ... endmodule` | Defines a hardware block and its ports. |
| `input`, `output` | Signals entering or leaving a block. |
| `wire` | Net driven by a continuous assignment or another block. |
| `reg` | Variable assigned inside a procedural block. It may represent combinational logic or stored state. |
| `[3:0]` | Four-bit vector, with bit 3 as the most significant bit. |
| `4'b1010`, `4'd10`, `4'hA` | The same four-bit value (10) in binary, decimal, and hexadecimal. |
| `begin ... end` | Groups multiple procedural statements. |

## 2. Operators

| Operator | Meaning |
| --- | --- |
| `&`, `\|`, `^`, `~` | Bitwise AND, OR, XOR, NOT |
| `&&`, `\|\|`, `!` | Logical AND, OR, NOT |
| `+`, `-`, `==`, `!=` | Arithmetic and comparison |
| `<<`, `>>` | Shift left and shift right |
| `condition ? x : y` | Select x if the condition is true, otherwise y. |
| `{a, b}` | Concatenate signals a and b. |

## 3. Combinational vs. sequential assignments

| Combinational | Clocked sequential |
| --- | --- |
| `assign` for a single expression, or `always @(*)` for procedural logic | `always @(posedge clk)` |
| Blocking assignment `=` within combinational blocks | Nonblocking assignment `<=` for clocked state |
| Output follows the current inputs | State updates at the clock edge |

**Combinational example** (declare the procedural output as `output reg y`):

```verilog
always @(*) begin
    if (enable)
        y = ~a;
    else
        y = 1'b0;
end
```

With `if/else` or `case`, assign every combinational output on every path. Include an appropriate default to avoid unintended latches.

**Clocked example** (declare the procedural output as `output reg q`):

```verilog
always @(posedge clk) begin
    if (reset)
        q <= 1'b0;
    else
        q <= d;
end
```

This is a one-bit D flip-flop with an active-high synchronous reset. Reset is sampled at a rising clock edge.

## 4. Day 2 practice

| Exercise | Verify |
| --- | --- |
| [AND gate](https://hdlbits.01xz.net/wiki/Andgate) | Check all four input combinations. |
| [2-to-1 mux](https://hdlbits.01xz.net/wiki/Mux2to1) | Check both select values and different inputs. |
| [4-bit counter](https://hdlbits.01xz.net/wiki/Count15) | Reset on a rising edge, increment each cycle, wrap from 15 to 0. |

Keep the required `top_module` name on HDLBits. Save solutions with meaningful, distinct module names in your project. When simulation fails, inspect the expected output and the first mismatch.

**Reading:** [ASIC World Part I](https://www.asic-world.com/verilog/verilog_one_day1.html) · [Part II](https://www.asic-world.com/verilog/verilog_one_day2.html)

