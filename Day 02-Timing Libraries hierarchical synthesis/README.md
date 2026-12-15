# Day 2 – Timing Libraries, Hierarchical vs Flat Synthesis & Flip-Flop Coding Styles

## Overview

Day 2 of the RTL Design and Synthesis Workshop focuses on understanding standard-cell timing libraries, exploring design hierarchy, comparing hierarchical and flat synthesis, and learning how different flip-flop coding styles affect synthesis.

The practical exercises use **Yosys** and the **SkyWater SKY130 High-Density standard-cell library**.

## Tools and Technologies

- Ubuntu Linux
- Yosys 0.7
- Sky130 Standard Cell Library
- GVim
- Verilog HDL
- GTKWave

---

## 1. Understanding the Timing Library (.lib)

A Liberty file (`.lib`) contains the electrical, timing, and power characteristics of standard cells used during synthesis.

Library used in this exercise:

`sky130_fd_sc_hd__tt_025C_1v80.lib`

### Understanding the Library Name

| Term | Description |
|---|---|
| fd | SkyWater Foundry |
| sc | Standard Cell |
| hd | High Density |
| tt | Typical Process |
| 025C | Temperature: 25°C |
| 1v80 | Supply Voltage: 1.8 V |

### Information Available in a Liberty File

- Cell area
- Internal power
- Leakage power
- Pin capacitance
- Input and output pin details
- Timing arcs
- Rise and fall transition information

The library provides different drive-strength versions of standard cells. These variations help designers make trade-offs between area, power, and timing.

## 2. Hierarchical Synthesis

Hierarchical synthesis maintains the original module structure of an RTL design.

For this experiment, a design contains two submodules:

- `sub_module1`: Performs an AND operation.
- `sub_module2`: Performs an OR operation.

The top module connects these two submodules.

### RTL Design

File: `multiple_modules.v`

```verilog
module sub_module1 (input a, input b, output y);
    assign y = a & b;
endmodule

module sub_module2 (input a, input b, output y);
    assign y = a | b;
endmodule

module multiple_modules (
    input a,
    input b,
    input c,
    output y
);

    wire net1;

    sub_module1 u1 (.a(a), .b(b), .y(net1));
    sub_module2 u2 (.a(net1), .b(c), .y(y));

endmodule
```

### Yosys Commands

```tcl
read_liberty -lib ../my_lib/lib/sky130_fd_sc_hd__tt_025C_1v80.lib
read_verilog multiple_modules.v
synth -top multiple_modules
abc -liberty ../my_lib/lib/sky130_fd_sc_hd__tt_025C_1v80.lib
show multiple_modules
write_verilog -noattr multiple_modules_hier.v
```

### Observation

The synthesized design retains its module hierarchy. The top-level design contains instances of the two submodules instead of representing the entire circuit as one flattened logic network.
<img width="953" height="997" alt="hierachial synthesis" src="https://github.com/user-attachments/assets/65f063f0-b128-46f8-9a11-34ecc83d8ff3" />


## 3. Flat Synthesis

Flat synthesis removes the submodule boundaries and combines the design into a single module.

The Yosys `flatten` command performs this operation.

### Commands

```tcl
flatten
show
write_verilog -noattr multiple_modules_flat.v
```

### Observation

After flattening, the internal logic of the submodules becomes part of the top-level design.

This allows synthesis tools to optimize logic across module boundaries.

For this design, the Boolean expression is:

`y = (a & b) | c`

The final mapped circuit may use separate AND and OR cells or an equivalent combined logic cell, depending on the technology-mapping optimization.

<img width="1911" height="838" alt="flat synthesis" src="https://github.com/user-attachments/assets/4204b0ad-fcf4-4a50-8763-d16b61147a8c" />

---

## 4. Flip-Flop Coding Styles and Optimization

This section explores how sequential logic is represented in Verilog and how Yosys maps flip-flop structures to available standard cells.

Topics covered:

- D Flip-Flop
- Asynchronous Reset
- Asynchronous Set
- Synchronous Reset
- Synchronous Set
- Reset and Set combinations
- Flip-flop optimization

### D Flip-Flop

A D Flip-Flop stores one bit of information. Its output updates according to the clock and the specified control conditions.

### Asynchronous Reset

An asynchronous reset affects the flip-flop independently of the active clock edge.

### Synchronous Reset

A synchronous reset takes effect only when the specified active clock edge occurs.

### Synthesis and Mapping

The `dfflibmap` command is used to map internal flip-flop representations to sequential cells available in the selected Liberty library.

Example command:

```tcl
dfflibmap -liberty ../my_lib/lib/sky130_fd_sc_hd__tt_025C_1v80.lib
```

The actual mapped cells depend on the flip-flop functionality supported by the library.

### Screenshots
<img width="1912" height="1010" alt="asyncres" src="https://github.com/user-attachments/assets/c631854a-7784-413d-9a82-e8be7976d96e" />
<img width="1917" height="1012" alt="async set" src="https://github.com/user-attachments/assets/68ce43e4-fb9b-4859-8df5-c0e2c2d4bcf4" />
<img width="1916" height="1013" alt="sync reset" src="https://github.com/user-attachments/assets/13ecc84d-8a98-4fb4-846c-e3a368092b06" />

---

## 4. Logical Optimization – Constant Multiplication

This experiment demonstrates how Yosys optimizes arithmetic operations involving constant values. Instead of generating unnecessary hardware for multiplication, the synthesis tool can simplify the logic into direct wiring connections.

### Experiment 1: Multiplication by 2 (`mul2.v`)

The objective is to implement multiplication of a 3-bit input by 2 and store the result in a 4-bit output.

**Verilog code:**

```verilog
module mul2 (
    input  [2:0] a,
    output [3:0] y
);

assign y = a * 2;

endmodule
```

**Mathematical representation:**

Multiplication by 2 is equivalent to shifting the binary value left by one position.

For example:

`a = 3'b011`

`y = 4'b0110`

**Yosys commands:**

```tcl
read_verilog mul2.v
synth -top mul2
show
write_verilog -noattr mul2_netlist.v
```

**Observation:**

Yosys optimizes the constant multiplication into wiring connections. No separate multiplier hardware is required.

<img width="1906" height="1002" alt="mul2" src="https://github.com/user-attachments/assets/d7bfde4f-9712-45a3-a8e5-eeb8678b5501" />

### Experiment 2: Multiplication by 9 (`mul8.v`)

This experiment implements multiplication of a 3-bit input by 9.

**Verilog code:**

```verilog
module mul8 (
    input  [2:0] a,
    output [5:0] y
);

assign y = a * 9;

endmodule
```

**Mathematical representation:**

`9 × a = (8 × a) + a`

Since multiplication by 8 shifts the binary value left by three positions, the result can be represented by appending the original input bits to the shifted value.

For example:

`a = 3'b011`

`8 × a = 24`

`9 × a = 27`

`y = 6'b011011`

**Yosys commands:**

```tcl
read_verilog mul8.v
synth -top mul8
show
write_verilog -noattr mul8_netlist.v
```
<img width="1917" height="1010" alt="mul8" src="https://github.com/user-attachments/assets/0314dc92-905c-47a2-98fd-5faa10306217" />


## 5. Key Learnings

Through these practical exercises, I explored:

1. The structure and purpose of Liberty timing libraries.
2. The significance of process, voltage, and temperature variations.
3. Different standard-cell drive strengths.
4. Hierarchical synthesis and module-level design organization.
5. Flat synthesis and logic optimization across module boundaries.
6. Generation and inspection of synthesized Verilog netlists.
7. Flip-flop coding styles and sequential-cell mapping.

## Conclusion

Day 2 provides practical exposure to the relationship between RTL descriptions, standard-cell libraries, and synthesis optimization.

The exercises demonstrate how design hierarchy affects synthesis representation and how technology libraries influence the mapping of combinational and sequential logic.
