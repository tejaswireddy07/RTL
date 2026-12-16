# Day 5 – If, Case, For Loop and For Generate

## Introduction

Day 5 focuses on different Verilog coding constructs used to describe combinational and structural hardware.

The practical exercises explore how conditional statements, case statements, loops, and generate blocks are interpreted during synthesis.

An important part of this session is understanding how incomplete coding constructs can introduce unintended hardware such as latches.
## Tools Used

- Verilog HDL
- Yosys 0.7
- Icarus Verilog
- GTKWave
- GVim
- SKY130 Standard Cell Library

## 1. Incomplete "if" Constructs

An `if` statement is commonly used to describe conditional logic in Verilog.

When an output is not assigned in every possible execution path, the synthesis tool may infer a latch to preserve its previous value.

### Case 1: `incomp_if`

This design contains an `if` condition without an accompanying `else` statement.

```verilog
module incomp_if(
    output reg y,
    input wire i0,
    input wire i1,
    input wire i2
);

always @(*) begin
    if(i0)
        y <= i1;
end

endmodule
```

**Observation:**

- When `i0` is high, `y` follows `i1`.
- When `i0` is low, no new value is assigned to `y`.
- The previous output value must be retained.
- Therefore, synthesis infers a latch.

**Screenshots:**
<img width="1892" height="975" alt="day5 incomp if rtl" src="https://github.com/user-attachments/assets/2faeb2cd-a411-4b6e-8099-dc237161cb62" />

<img width="1906" height="1017" alt="day5 incomp  if synth" src="https://github.com/user-attachments/assets/5f37027a-df42-4c0d-8660-2a9243edeb44" />

### Case 2: `incomp_if2`

This example uses multiple conditional branches but does not provide assignments for every possible condition.

The missing assignment path causes the output to retain its previous value.

**Observation:**

The design demonstrates how incomplete conditional coding can result in latch inference even when multiple `if` and `else if` conditions are used.

**Screenshots:**
<img width="1912" height="1010" alt="day5 incomp if2 rtl" src="https://github.com/user-attachments/assets/2f3f04fe-7734-4b56-add8-b8e3eb499b81" />
<img width="1897" height="1017" alt="day5 incom if2 synth" src="https://github.com/user-attachments/assets/8517bde7-f0f8-47a1-b6d4-2e95fa928b53" />


---

## 2. Incomplete "case" Constructs

A `case` statement selects an output based on the value of a selector signal.

If some possible selector combinations are not covered and no default assignment is provided, the output may retain its previous value.

This can result in latch inference.

### `incomp_case`

The design uses a two-bit selector, but only two selector combinations are assigned.

**Observation:**

- The specified case branches assign values to the output.
- Other selector combinations have no assignment.
- The previous output value is retained for those conditions.
- Yosys identifies the need for storage and infers a latch.

**Screenshots:**

<img width="1897" height="1011" alt="day5 incomp case rtl" src="https://github.com/user-attachments/assets/383f771a-e880-4001-9865-2c8e83e6c75a" />
<img width="1917" height="1020" alt="day5 incomp case synth" src="https://github.com/user-attachments/assets/516814dd-fb83-465b-8a29-9f1db2b3c2e2" />

---

## 3. Complete "case" Constructs

A complete `case` statement assigns an output for every possible selector condition.

This helps describe combinational logic without requiring storage elements.

### `comp_case`

This design uses a default branch to cover the selector combinations not explicitly listed.

**Observation:**

- Each selector condition has a defined output.
- The default branch handles the remaining combinations.
- No previous output value needs to be retained.
- The design can be implemented as combinational logic without latch inference.

**Screenshots:**
<img width="1917" height="1010" alt="day5 comp case rtl" src="https://github.com/user-attachments/assets/97374d7d-be40-4b34-82c3-1da548178877" />
<img width="1902" height="1012" alt="day 5 comp case synth" src="https://github.com/user-attachments/assets/feee3c80-2c18-4528-b25e-f3a053ce20a5" />


---

## 4. Partial "case" Constructs

A partial case assignment occurs when different output signals receive assignments in different branches.

Even when a `default` branch is present, an individual output may still be unassigned in one or more branches.

### `partial_case_assign`

This experiment contains two output signals, `y` and `x`.

Different case branches assign different combinations of values to these outputs.

**Observation:**

- Some branches assign values to both outputs.
- Other branches update only one output.
- The output without an assignment must retain its previous value.
- Consequently, a latch can be inferred for that output.

This demonstrates that every output must be assigned in every possible branch to describe complete combinational logic.

**Screenshots:**

<img width="1901" height="1021" alt="day5 partial comp synth" src="https://github.com/user-attachments/assets/1406d817-0f13-40ac-a1df-fdabeee2523b" />

---

## 5. Bad "case" Constructs

This experiment demonstrates an incorrect or problematic case-item description.

### `bad_case`

The design uses an unusual case item involving a wildcard-like symbol.

The purpose of this exercise is to examine how the simulator and synthesis tool interpret case conditions and whether the resulting hardware matches the intended behavior.

**Observation:**

- Case-item syntax and matching rules are important.
- Incorrect or unsupported case expressions can produce unexpected behavior.
- RTL simulation and synthesized logic should be checked carefully.
- Gate-level simulation can help identify functional differences after synthesis.

**Screenshots:**
<img width="1901" height="1008" alt="day5 bad case rtl" src="https://github.com/user-attachments/assets/ff2c59c5-f232-4060-8c09-3681beb04bcc" />


---

## 6. Generate Constructs

Generate constructs are used to create repeated hardware structures during elaboration.

They are especially useful when a design contains multiple similar components.

The practical exercises explore three approaches to describing repeated logic.

### 6.1 MUX Using For Loop Inside Always Block

**File:** `mux_generate.v`

This experiment implements a multiplexer using a `for` loop inside an `always` block.

The input signals are combined into a vector, and the selector determines which input is assigned to the output.

**Observation:**

- A loop is used to examine the possible input positions.
- The selector is compared with the loop variable.
- The matching input is selected for the output.
- The design demonstrates a procedural approach to describing a multiplexer.

**Screenshots:**
<img width="1897" height="1018" alt="day5 mux" src="https://github.com/user-attachments/assets/ca24567b-4e73-4778-b889-1cc2d2d2e6f1" />
<img width="1897" height="1017" alt="day 5 mux synth" src="https://github.com/user-attachments/assets/8ff7b6b3-1038-4d49-9741-3165a261fcde" />


### 6.2 DEMUX Using Case Inside Always Block

**File:** `demux_case.v`

This experiment describes a demultiplexer using a `case` statement.

The input signal is directed to one of several output lines depending on the selector value.

**Observation:**

- The output vector is initialized to zero.
- The case statement identifies the selected output.
- Only the selected output receives the input signal.
- The remaining outputs stay at zero.

This demonstrates how case statements can be used to describe selection and distribution logic.

**Screenshots:**
<img width="1897" height="1008" alt="day5 demux rtl" src="https://github.com/user-attachments/assets/4b29fbef-9621-474b-a09c-e01d60a9301b" />

<img width="1897" height="1017" alt="day5 demux synth" src="https://github.com/user-attachments/assets/6716a3e3-5a11-400c-b6c0-7d8c9c376ea8" />

### 6.3 For Inside Generate Block

This experiment demonstrates structural hardware generation using a Verilog `generate` block.

The Ripple Carry Adder (RCA) is constructed by connecting multiple Full Adder (FA) modules.

A `genvar` variable controls the repeated module instantiation.

**Design Components:**

- Full Adder module (`fa`)
- Ripple Carry Adder module (`rca`)
- Generate-for loop
- Intermediate sum and carry signals

**Working Principle:**

1. Each Full Adder receives two input bits and a carry input.
2. It produces a sum bit and a carry output.
3. The carry output is connected to the next Full Adder.
4. The generate loop creates repeated Full Adder instances.
5. The final carry is connected to the most significant output bit.

**Observation:**

The generate construct reduces repetitive RTL coding and provides a structured method for creating larger hardware designs.

**Screenshots:**
<img width="1901" height="1011" alt="day5 rca rtl" src="https://github.com/user-attachments/assets/ba3f16d6-afc0-41c9-982a-fe2a2ac1986a" />
<img width="1897" height="963" alt="day 5 rca synth" src="https://github.com/user-attachments/assets/8496f053-423c-4a09-88ef-bffb3c0e2435" />
<img width="1896" height="997" alt="day 5 rca gls" src="https://github.com/user-attachments/assets/8111233b-e738-4dec-bfab-b93e54c23557" />


## 7. Key Learnings

Through the Day 5 practical exercises, I explored:

- How incomplete `if` statements can infer latches.
- The importance of covering all possible conditions.
- Differences between incomplete and complete case statements.
- How partial assignments affect individual output signals.
- Potential problems with incorrect case-item descriptions.
- Using loops to describe repetitive combinational logic.
- Implementing multiplexers and demultiplexers.
- Creating repeated hardware using generate-for constructs.
- Building a Ripple Carry Adder using Full Adder modules.
- Understanding the relationship between RTL coding style and synthesized hardware.

## Conclusion

Day 5 provides practical experience with Verilog control statements and structural design techniques.

The exercises demonstrate how coding style influences the hardware inferred by synthesis tools. They also show how generate constructs simplify the description of repetitive digital circuits.

Understanding these concepts is essential for writing synthesizable, predictable, and efficient RTL code.

