# Day 1 – RTL Design and Synthesis Using SKY130

## Introduction

Day 1 focuses on understanding the basic RTL-to-synthesis workflow and getting familiar with the tools used in digital hardware design.

During these practical sessions, I explored Verilog coding, functional simulation, synthesis using Yosys, standard-cell libraries, and basic module hierarchy.

The exercises helped me understand how a Verilog design is converted into a hardware representation.

## Tools and Environment

The following tools were used during the practical sessions:

| Tool | Purpose |
|---|---|
| Ubuntu on WSL | Linux working environment |
| Icarus Verilog | RTL simulation |
| GTKWave | Waveform analysis |
| Yosys 0.7 | Logic synthesis |
| GVim | Verilog and library file inspection |
| SKY130 PDK | Standard-cell technology library |

---

## Lab 1 – Setting Up the Design Environment

The first exercise involved preparing the Linux environment and exploring the workshop directory structure.

### Activities
- Accessed the workshop files in Ubuntu.
- Explored the Verilog source directory.
- Checked the required EDA tools.
- Understood the role of each tool in the RTL design flow.

<img width="943" height="1020" alt="gitcloning" src="https://github.com/user-attachments/assets/5bf06636-f91a-4ff4-a9b7-190303244ea6" />


## Lab 2 – Functional Simulation of a 2:1 Multiplexer

The second exercise focused on writing and simulating a basic 2:1 multiplexer using Verilog.

A 2:1 MUX selects one of two input signals based on the select line.

### Boolean Expression

`Y = (A & ~S) | (B & S)`

### Verilog Design

File: `good_mux.v`

```verilog
module good_mux (
    input i0,
    input i1,
    input sel,
    output reg y
);

always @(*) begin
    if (sel)
        y = i1;
    else
        y = i0;
end

endmodule
```

### Simulation Testbench

File: `tb_good_mux.v`

The testbench applies different input combinations and checks the output for both select-line conditions.

### Simulation Commands

```bash
iverilog good_mux.v tb_good_mux.v -o mux_sim
vvp mux_sim
```

To inspect the waveform:

```bash
gtkwave dump.vcd
```

### Observation

The simulation confirms that the output follows the selected input according to the select signal.
<img width="1920" height="1012" alt="mux gtkwaveform" src="https://github.com/user-attachments/assets/0236a997-d4c9-460c-a259-ba1ec1693608" />


## Lab 3 – Logic Synthesis Using Yosys

This exercise introduced the synthesis process using Yosys.

The objective was to convert the RTL description of the multiplexer into a gate-level representation.

### Synthesis Commands

Start Yosys and execute:

```tcl
read_liberty -lib ../my_lib/lib/sky130_fd_sc_hd__tt_025C_1v80.lib
read_verilog good_mux.v
synth -top good_mux
abc -liberty ../my_lib/lib/sky130_fd_sc_hd__tt_025C_1v80.lib
show
```

### Understanding the Flow

1. `read_liberty` loads the standard-cell library.
2. `read_verilog` reads the RTL source.
3. `synth` performs logic synthesis.
4. `abc` maps the logic into available standard cells.
5. `show` displays the synthesized circuit.

### Observation

The RTL multiplexer is converted into a network of standard cells available in the SKY130 library.

This exercise demonstrates the transition from behavioral Verilog code to a synthesized logic circuit.

<img width="970" height="1008" alt="Screenshot 2026-12-14 121841" src="https://github.com/user-attachments/assets/0e9c8964-9033-434c-a332-e8ba32487992" />


## Lab 4 – Exploring the SKY130 Timing Library

This exercise introduced the Liberty file format and its importance in the synthesis process.

Library examined:

`sky130_fd_sc_hd__tt_025C_1v80.lib`

### Library Parameters

| Parameter | Meaning |
|---|---|
| sky130 | SKY130 technology |
| fd_sc | Standard-cell library |
| hd | High-density cells |
| tt | Typical process corner |
| 025C | 25°C temperature |
| 1v80 | 1.8 V supply voltage |

### Important Library Information

A Liberty file describes the characteristics of standard cells, including:

- Cell area
- Pin information
- Timing characteristics
- Power information
- Input capacitance
- Rise and fall delays
- Operating conditions

### Opening the Library

```bash
gvim ../my_lib/lib/sky130_fd_sc_hd__tt_025C_1v80.lib
```

### Observation

The library contains information required by synthesis and timing-analysis tools to understand the available standard cells and their characteristics.

## Lab 5 – Working with Multiple Verilog Modules

This exercise introduced modular RTL design using separate Verilog modules.

The design contains two submodules connected through a top-level module.

### Design Structure

**Submodule 1:** Performs an AND operation.

**Submodule 2:** Performs an OR operation.

**Top module:** Connects both submodules to form the complete logic.

### Verilog Implementation

File: `multiple_modules.v`

```verilog
module sub_module1 (input a, input b, output y);
    assign y = a & b;
endmodule

module sub_module2 (input a, input b, output y);
    assign y = a | b;
endmodule

module multiple_modules (input a, input b, input c, output y);

    wire net1;

    sub_module1 u1 (.a(a), .b(b), .y(net1));
    sub_module2 u2 (.a(net1), .b(c), .y(y));

endmodule
```

### Logic Representation

The intermediate signal is:

`net1 = a & b`

The final output is:

`y = net1 | c`

Therefore:

`y = (a & b) | c`

### Yosys Commands

```tcl
read_verilog multiple_modules.v
synth -top multiple_modules
show multiple_modules
```

To synthesize an individual submodule:

```tcl
synth -top sub_module1
show
```

### Observation

The exercise demonstrates how a larger design can be divided into smaller functional blocks and connected through module instances.

It also provides an introduction to hierarchy handling during synthesis.


## Key Takeaways from Day 1

Through these exercises, I gained practical exposure to:

1. Setting up a Linux-based RTL design environment.
2. Writing basic Verilog modules.
3. Understanding the operation of a 2:1 multiplexer.
4. Running RTL simulations using Icarus Verilog.
5. Analyzing simulation waveforms using GTKWave.
6. Performing logic synthesis using Yosys.
7. Understanding standard-cell mapping.
8. Exploring SKY130 Liberty timing libraries.
9. Creating modular RTL designs using multiple Verilog modules.
10. Viewing synthesized logic schematics.

## Conclusion

Day 1 provided a foundation in RTL design and synthesis. The practical exercises helped me understand how Verilog code is simulated, synthesized, and mapped to standard cells.

These concepts form the starting point for exploring more advanced synthesis techniques, timing analysis, and digital hardware optimization.
