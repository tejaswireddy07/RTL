# Day 4 – Gate-Level Simulation, Blocking vs Non-Blocking Assignments and Synthesis-Simulation Mismatch

## 1. Introduction to Gate-Level Simulation (GLS)

RTL simulation helps verify whether a Verilog design behaves according to its intended functionality. After synthesis, however, the RTL description is transformed into a gate-level netlist containing standard-cell components.

Gate-Level Simulation (GLS) is the process of simulating this synthesized netlist to check whether the original design functionality is maintained.

The main purpose of GLS is to compare the behavior of the RTL design with its synthesized hardware implementation.
## Tools Used

- **Icarus Verilog** – Used for RTL and gate-level simulations.
- **Yosys** – Used for synthesis and gate-level netlist generation.
- **GTKWave** – Used to inspect and compare simulation waveforms.
- **SKY130 HD Standard Cell Library** – Provides standard-cell definitions and Verilog simulation models.
- **GVim** – Used to inspect and edit Verilog source files.

### 1.1 RTL Simulation vs Gate-Level Simulation

| RTL Simulation | Gate-Level Simulation |
|---|---|
| Uses the original Verilog RTL code. | Uses the synthesized gate-level netlist. |
| Represents the design through behavioral statements. | Represents the circuit using standard cells. |
| Checks the intended design functionality. | Verifies the synthesized implementation. |
| Does not require standard-cell simulation models. | Requires standard-cell Verilog models. |

### 1.2 GLS Flow

The functional GLS process involves the following steps:

1. Prepare the RTL design and its testbench.
2. Run RTL simulation using Icarus Verilog.
3. Synthesize the design using Yosys.
4. Generate the corresponding gate-level netlist.
5. Simulate the netlist with standard-cell models.
6. Compare the RTL and GLS waveforms.

**Note:** Timing-aware GLS uses SDF annotation to include cell and interconnect delays. The practical exercises in this session focus on functional GLS.

---

## 2. Functional GLS – Ternary Operator MUX

This experiment demonstrates how a simple 2:1 multiplexer is simulated before and after synthesis.

The MUX is described using the Verilog conditional (ternary) operator.

### 2.1 RTL Code

The ternary operator selects the output based on the value of the select signal.

```verilog
assign y = sel ? i1 : i0;
```

Its operation is:

- If `sel = 1`, output `y` takes the value of `i1`.
- If `sel = 0`, output `y` takes the value of `i0`.

### 2.2 RTL Simulation

The RTL design is compiled and simulated using Icarus Verilog.

**Commands:**

```bash
iverilog ternary_operator_mux.v tb_ternary_operator_mux.v
./a.out
gtkwave tb_ternary_operator_mux.vcd
```

GTKWave is used to examine the input signals, select line, and output transitions.

### 2.3 Synthesis Using Yosys

The MUX RTL is converted into a standard-cell-based implementation using the SKY130 library.

**Yosys commands:**

```tcl
read_liberty -lib ../my_lib/lib/sky130_fd_sc_hd__tt_025C_1v80.lib
read_verilog ternary_operator_mux.v
synth -top ternary_operator_mux
dfflibmap -liberty ../my_lib/lib/sky130_fd_sc_hd__tt_025C_1v80.lib
abc -liberty ../my_lib/lib/sky130_fd_sc_hd__tt_025C_1v80.lib
write_verilog -noattr ternary_operator_mux_net.v
```

The generated file `ternary_operator_mux_net.v` contains the synthesized gate-level representation.

### 2.4 Gate-Level Simulation

The generated netlist is simulated using the SKY130 standard-cell Verilog models and the original testbench.

**Commands:**

```bash
iverilog ../my_lib/verilog_model/primitives.v ../my_lib/verilog_model/sky130_fd_sc_hd.v ternary_operator_mux_net.v tb_ternary_operator_mux.v
./a.out
gtkwave tb_ternary_operator_mux.vcd
```

### 2.5 Simulation Results
<img width="1911" height="945" alt="day4 ternary operator mux" src="https://github.com/user-attachments/assets/e654366a-e521-4db2-b58e-96f18df36796" />
<img width="1905" height="1022" alt="day4 ternary operator mux synth" src="https://github.com/user-attachments/assets/a60b8d2e-f585-4ae6-8b7a-8b77fbfc3089" />
<img width="1916" height="1002" alt="day4 3 ternary gls" src="https://github.com/user-attachments/assets/f2a82d3e-37f9-4e5f-8b28-beaaa1bc0d3b" />


**Observations:**

- The RTL waveform represents the original Verilog implementation.
- The gate-level waveform represents the synthesized circuit.
- The schematic displays the mapped MUX logic.
- Both simulations demonstrate the expected selection behavior.

**Conclusion:** The synthesized implementation maintains the functionality described in the original RTL.

---

## 3. Synthesis-Simulation Mismatch Due to Missing Sensitivity List

RTL simulation and synthesized hardware may behave differently when combinational logic is not described correctly.

One common reason for this difference is an incomplete sensitivity list in an `always` block.

### 3.1 Understanding the Sensitivity List

Consider the following Verilog example:

```verilog
always @(sel)
begin
    if (sel)
        d = b;
    else
        d = a;
end
```

In this implementation, only `sel` is included in the sensitivity list.

**Simulation behavior:**

- The block executes whenever `sel` changes.
- Changes in `a` or `b` alone do not trigger the block.
- The output may therefore retain an earlier value during RTL simulation.

However, the synthesized combinational circuit behaves like a MUX and responds to changes in its input signals.

### 3.2 Correct Coding Style

For combinational logic, `always @(*)` is preferred because it automatically includes the signals read inside the block in the sensitivity list.

```verilog
always @(*)
begin
    if (sel)
        d = b;
    else
        d = a;
end
```

This avoids the incomplete sensitivity-list problem.

### 3.3 Simulation Results
<img width="1907" height="991" alt="day4 badmux" src="https://github.com/user-attachments/assets/394221d2-d160-4e15-a2f2-e595755fadac" />
<img width="1892" height="995" alt="day4 badmux gls" src="https://github.com/user-attachments/assets/2b5458a3-e896-4b02-abc6-a7c03bccb8ca" />


**Observations:**

- RTL simulation may retain an old output when only the data inputs change.
- The synthesized MUX responds to its input changes.
- The difference between the two waveforms demonstrates the simulation mismatch.

**Conclusion:** Complete sensitivity lists are essential when describing combinational logic. Using `always @(*)` helps ensure that RTL simulation represents the intended combinational behavior.

---

## 4. Blocking and Non-Blocking Assignments

Verilog provides two procedural assignment operators: blocking (`=`) and non-blocking (`<=`).

Understanding their execution behavior is important for writing reliable RTL code.

| Blocking Assignment (`=`) | Non-Blocking Assignment (`<=`) |
|---|---|
| Executes immediately. | Schedules updates for the end of the current simulation time step. |
| Follows procedural statement order. | Evaluates right-hand-side values before applying scheduled updates. |
| Commonly used in combinational logic. | Commonly used in sequential logic. |

### 4.1 Blocking Assignment – Combinational Logic

Consider the following code:

```verilog
always @(*)
begin
    d = x & c;
    x = a | b;
end
```

Here:

- `a`, `b`, and `c` are input signals.
- `x` is an intermediate signal.
- `d` is the output.

Blocking assignments execute one statement at a time.

Therefore, `d` uses the value of `x` available before the assignment `x = a | b` is executed.

Now consider changing the statement order:

```verilog
always @(*)
begin
    x = a | b;
    d = x & c;
end
```

In this version, `x` is calculated first, and `d` uses its updated value.

This demonstrates why the order of blocking assignments matters during RTL simulation.

The intended combinational relationship is:

```verilog
d = (a | b) & c;
```

**Screenshot 3 – Blocking Assignment and Simulation Comparison**
<img width="1902" height="988" alt="day4 blocking cavient rtl" src="https://github.com/user-attachments/assets/1caa9ff0-ced7-4466-a08d-97c6d7d1c567" />
<img width="1907" height="1008" alt="day4 blocking caveat synth" src="https://github.com/user-attachments/assets/b6cded4d-0ffe-435a-b2a2-c21e4665ec78" />
<img width="1900" height="1016" alt="day4 blocking caveat gls" src="https://github.com/user-attachments/assets/9b298b88-1213-456d-bdd0-41adb22c857d" />


**Observations:**

- The RTL waveform demonstrates the effect of statement ordering.
- Blocking assignments update variables immediately.
- The synthesized circuit represents the inferred combinational logic.
- Different statement orders can produce different simulation results.

**Conclusion:** Blocking assignments require careful ordering, particularly when intermediate variables are used in combinational logic.

### 4.2 Blocking Assignment – Sequential Logic

Consider a two-stage shift-register implementation:

```verilog
always @(posedge clk)
begin
    q = q0;
    q0 = d;
end
```

With blocking assignments:

1. `q` receives the current value of `q0`.
2. `q0` receives the value of `d`.

If the statements are reversed:

```verilog
always @(posedge clk)
begin
    q0 = d;
    q = q0;
end
```

The first statement updates `q0` immediately. Consequently, `q` receives the newly assigned value rather than the previous value.

This changes the behavior of the sequential circuit and can result in an implementation different from the intended shift-register structure.

### 4.3 Non-Blocking Assignment – Recommended Sequential Coding Style

The recommended coding style for the two-stage shift register is:

```verilog
always @(posedge clk)
begin
    q  <= q0;
    q0 <= d;
end
```

With non-blocking assignments, both right-hand-side expressions are evaluated before the scheduled register updates take place.

Therefore:

- `q` receives the previous value of `q0`.
- `q0` receives the current value of `d`.
- Both registers update at the end of the simulation time step.
- The result does not depend on the order of the statements.

**Key Takeaway:** Blocking assignments are generally preferred for combinational procedural logic, while non-blocking assignments are recommended for sequential logic.

---

## 5. Key Learnings

Through the Day 4 practical exercises, I understood:

- The purpose and working flow of Gate-Level Simulation.
- The differences between RTL and gate-level simulation.
- How to generate a synthesized netlist using Yosys.
- How to simulate SKY130 standard-cell netlists using Icarus Verilog.
- How missing sensitivity-list signals can create simulation mismatches.
- The difference between blocking and non-blocking assignments.
- Why statement order matters when using blocking assignments.
- Why non-blocking assignments are preferred for clocked sequential logic.
- The difference between functional GLS and timing-aware GLS.

---
