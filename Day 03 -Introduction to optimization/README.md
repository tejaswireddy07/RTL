# Day 3: Introduction to Logic Optimizations

## Objective

The objective of this session is to understand how Yosys optimizes combinational and sequential circuits. The practical exercises explore constant propagation, Boolean simplification, flip-flop optimization, and removal of redundant hardware.

## Tools Used

- Verilog HDL
- Yosys
- Icarus Verilog
- GTKWave
- SKY130 Standard Cell Library
## 1. Combinational Logic Optimization

Combinational optimization improves the implementation of digital circuits by simplifying logic expressions without changing their expected output.

The main techniques explored are:

- **Constant Propagation:** Identifies fixed logic values and replaces unnecessary operations with simpler expressions.
- **Boolean Logic Optimization:** Uses Boolean algebra and logic transformations to reduce the number of gates required.

### Lab 1: `opt_check`

This experiment examines a multiplexer whose one input is connected to logic zero. Yosys simplifies the original multiplexer logic into an equivalent AND gate.

**Commands used:**

```tcl
read_liberty -lib ../lib/sky130_fd_sc_hd__tt_025C_1v80.lib
read_verilog opt_check.v
synth -top opt_check
opt_clean -purge
abc -liberty ../lib/sky130_fd_sc_hd__tt_025C_1v80.lib
show
```

The `opt_clean -purge` command helps remove redundant cells and unused signals from the synthesized design.

<img width="1901" height="1015" alt="optcheck and" src="https://github.com/user-attachments/assets/75195d01-903d-4fcf-8849-f99a7b996cdf" />

### `opt_check2`

This experiment uses a multiplexer with one input connected to logic one. By applying constant propagation and Boolean simplification, the original logic is reduced to an equivalent OR-based implementation.

<img width="1917" height="1012" alt="opt check2" src="https://github.com/user-attachments/assets/2c6c5ced-1f93-4f52-803f-9f811f671f49" />

### `opt_check3`

The third experiment demonstrates how constant input connections affect multiplexer logic. Yosys simplifies the original circuit and produces an equivalent three-input AND gate.
<img width="1902" height="1021" alt="optcheck3" src="https://github.com/user-attachments/assets/c4bf51c0-08e4-45d7-9730-78a51688e178" />


### `opt_check4`

This design demonstrates another form of Boolean optimization. After synthesis, the original logic is transformed into an XNOR-equivalent implementation, showing how logic expressions can be simplified using Boolean identities.

<img width="1906" height="1012" alt="optcheck4" src="https://github.com/user-attachments/assets/5f0f09e9-9019-4802-94e8-af0de394ce11" />

###  `multiple_module`

This exercise explores optimization across multiple Verilog modules.

The original design is examined, and its module hierarchy is flattened before applying optimization. The resulting logic is simplified into a single standard-cell implementation.


###  `multiple_module_opt2`

This lab applies similar optimization techniques to another multi-module design. The hierarchy is combined, and Yosys optimizes the resulting logic to obtain a simpler implementation.

## 2. Sequential Logic Optimization

Sequential optimization focuses on improving circuits that contain flip-flops and other storage elements while maintaining their required clock-by-clock behavior.

The techniques discussed include:

- **Constant Propagation:** Uses fixed values and control conditions to simplify sequential circuits.
- **Retiming:** Changes register placement around combinational logic to improve timing.
- **Sequential Logic Cloning:** Creates additional copies of sequential elements when useful for timing and fanout.
- **State Optimization:** Simplifies state representation by identifying redundant or unnecessary states.

The effectiveness of these optimizations depends on the RTL description, synthesis settings, and target standard-cell library.

### 2.1 Constant Flip-Flop Examples

#### `dff_const1` and `dff_const2`

These two designs are used to examine how constant values and asynchronous reset conditions influence flip-flop synthesis.

- `dff_const1` demonstrates how the reset and data conditions affect the behavior of a sequential element.
- `dff_const2` demonstrates a case where the output can be treated as constant, allowing Yosys to eliminate unnecessary sequential hardware.

**Waveform comparison**

<img width="1912" height="1012" alt="const1 gtkwave" src="https://github.com/user-attachments/assets/99b32ca7-c87c-47fe-aae4-b90785b5e9bc" />
<img width="1917" height="1027" alt="const2 gtkwave" src="https://github.com/user-attachments/assets/35f21c83-e43d-42fc-acab-2ae10996bb7c" />

**Synthesized logic diagrams**

The synthesis results illustrate the difference between a design that requires a flip-flop and one that can be simplified to a constant output.

<img width="1901" height="1020" alt="dff const2" src="https://github.com/user-attachments/assets/bff4b5e2-10dc-4325-b729-3646c4c3d319" />

### 2.2 `dff_const3`: Sequential Dependency

This example contains two interconnected flip-flops. The output of one sequential element is used as the input of another.

The reset operation and clock-edge behavior determine how the two registers update over time.

Because the registers depend on one another, their behavior cannot simply be replaced with constant values.

**GTKWave observation**
<img width="1916" height="1015" alt="const3 gtkwave" src="https://github.com/user-attachments/assets/f3b4317a-d4a8-42d3-b162-1f4dd59d9e00" />


**Synthesized logic diagram**

<img width="1902" height="1022" alt="dff const3" src="https://github.com/user-attachments/assets/e52113e0-5466-4402-8c58-a27f9ffec822" />

The synthesis result retains both flip-flops because their sequential behavior is significant to the circuit.

### 2.3 `dff_const4`: Constant Sequential Optimization

This experiment investigates how reset and set conditions influence sequential logic.

The specified conditions cause the flip-flop outputs to become predictable constants. As a result, Yosys can simplify the design and remove unnecessary sequential elements.

<img width="1905" height="1010" alt="dff const4" src="https://github.com/user-attachments/assets/2cca9a91-bf2f-4f6b-9a2d-e5d4f0675e11" />

### 2.4 `dff_const5`: Registers Preserved

This example changes the reset conditions compared with the previous experiment.

The resulting sequential behavior requires the registers to remain in the design. Therefore, the synthesis result preserves the required flip-flop hardware.

<img width="1897" height="1017" alt="dff const5" src="https://github.com/user-attachments/assets/97ed7852-c3d7-440d-b7a6-9e30ea503963" />

These experiments show that flip-flop optimization depends on the complete sequential behavior, including reset conditions, set conditions, data inputs, and dependencies between registers.

## 3. Unused-Output Optimization

Synthesis tools examine which internal signals contribute to the observable outputs of a design.

Logic that does not influence any required output can be removed. This process helps reduce unnecessary hardware and improve implementation efficiency.

### 3.1 `counter_opt`

This design implements a three-bit counter, but the output depends only on the least significant bit, `count[0]`.

The remaining two counter bits do not affect the output. Therefore, Yosys can eliminate those unnecessary registers during optimization.

The resulting implementation requires only the logic needed to produce the observable output.

<img width="1900" height="1015" alt="counter opt" src="https://github.com/user-attachments/assets/7220b75e-c5d7-4be6-abea-b04a150d1ca9" />

### 3.2 `counter_opt2`

In this experiment, the counter output is modified to compare the complete counter value:

`q = (count == 3'b100)`

Unlike the previous example, all three counter bits are now required for the comparison operation.

Consequently, the upper counter bits contribute to the output and cannot be removed as unused logic.

<img width="1901" height="1020" alt="counter opt2" src="https://github.com/user-attachments/assets/338d9f3d-ae1e-4ce9-a05e-20f8ebacdaa1" />

## Key Learnings

- Understood constant propagation and Boolean simplification in combinational circuits.
- Explored how Yosys removes unnecessary logic using optimization passes.
- Studied how reset and set conditions influence flip-flop optimization.
- Observed the effect of sequential dependencies on register preservation.
- Learned how unused counter bits can be eliminated during synthesis.
- Compared different synthesized implementations and their hardware requirements.
- Understood the importance of preserving the intended circuit behavior during optimization.

## Conclusion

The Day 3 exercises demonstrate how synthesis optimization improves RTL implementations by simplifying logic expressions and eliminating unnecessary hardware.

By working with combinational circuits, flip-flops, and counter designs, I gained practical experience in understanding how Yosys analyzes RTL and produces optimized hardware structures.
