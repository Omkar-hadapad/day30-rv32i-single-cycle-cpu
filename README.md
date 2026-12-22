# Day 30 — 32-bit RISC-V Single-Cycle CPU

<p align="center">
  <b>Digital VLSI • Verilog RTL • RISC-V Architecture • Functional Verification • Cadence Genus</b>
</p>

<p align="center">
  <code>Specification → Architecture → RTL → Testbench → Simulation → Verification → Synthesis → PPA</code>
</p>

---

## 1. Project Information

| Item | Details |
|---|---|
| Project | Day 30 |
| Design | 32-bit RISC-V Single-Cycle CPU |
| Architecture | RISC-V RV32I subset |
| Top Module | `riscv_single_cycle_cpu` |
| Testbench | `tb_riscv_single_cycle_cpu_all_cases` |
| HDL | Verilog HDL |
| Datapath Width | 32 bits |
| Register Count | 32 |
| Instruction Memory | 64 words |
| Data Memory | 64 words |
| Simulation | Cadence Xcelium / NC-Sim |
| Synthesis | Cadence Genus 21.14 |
| Technology Library | TSMC18 |
| Status | Completed |

## 2. Project Overview

This project implements an educational 32-bit RISC-V single-cycle processor using Verilog HDL.

The processor executes a selected subset of RV32I instructions. Each instruction is designed to complete its execution within a single clock cycle.

The implementation demonstrates the fundamental organization of a processor datapath, instruction decoding, register operations, ALU functionality, memory access and control-flow operations.

## 3. Objective

- Design a 32-bit single-cycle processor.
- Implement instruction decoding and control logic.
- Integrate a register file and ALU.
- Support selected arithmetic and logical instructions.
- Implement load and store operations.
- Support conditional branches and jump instructions.
- Detect unsupported instructions.
- Verify processor behaviour using a self-checking testbench.
- Analyze synthesis area, power and setup timing.

## 4. Processor Concept

A single-cycle processor executes an instruction through its datapath and control logic within one clock cycle.

The main processing sequence is:

```text
Instruction Fetch
       ↓
Instruction Decode
       ↓
Register Read
       ↓
ALU / Address Calculation
       ↓
Memory Access
       ↓
Register Writeback
       ↓
Next PC Selection
```

The selected instruction determines the datapath operations and control signals.

## 5. Hardware Architecture

```text
             ┌─────────────────┐
             │  Program Counter│
             └────────┬────────┘
                      │
             ┌────────▼────────┐
             │ Instruction     │
             │ Memory          │
             └────────┬────────┘
                      │
             ┌────────▼────────┐
             │ Instruction     │
             │ Decoder / Control│
             └────────┬────────┘
                      │
             ┌────────▼────────┐
             │ Register File   │
             └────────┬────────┘
                      │
             ┌────────▼────────┐
             │ ALU             │
             └────────┬────────┘
                      │
             ┌────────▼────────┐
             │ Data Memory     │
             └────────┬────────┘
                      │
             ┌────────▼────────┐
             │ Writeback Logic │
             └─────────────────┘
```

## 6. Functional Specification

- 32-bit datapath.
- 32 architectural registers.
- 32-bit instruction width.
- Register `x0` always reads as zero.
- Program counter controls instruction sequencing.
- Instruction and data memory are modelled in the design.
- Arithmetic and logical operations use the ALU.
- Branch and jump instructions modify the PC.
- Unsupported instructions assert `illegal_instruction`.

## 7. Instruction Support

The implemented and tested instruction subset includes:

| Instruction | Operation |
|---|---|
| ADD | Register addition |
| SUB | Register subtraction |
| AND | Bitwise AND |
| OR | Bitwise OR |
| XOR | Bitwise XOR |
| ADDI | Immediate addition |
| ANDI | Immediate AND |
| ORI | Immediate OR |
| XORI | Immediate XOR |
| SW | Store word |
| LW | Load word |
| BEQ | Equal-condition branch |
| LUI | Load upper immediate |
| AUIPC | Add upper immediate to PC |
| JAL | Jump and link |
| JALR | Jump and link register |

**Scope:** This is a selected RV32I instruction subset, not a claim of complete RV32I compliance.

## 8. Instruction Encoding

The testbench includes instruction-encoding functions for the following formats:

```text
R-type
I-type
S-type
B-type
U-type
J-type
```

Encoding functions:

```verilog
enc_r()
enc_i()
enc_s()
enc_b()
enc_u()
enc_j()
```

These functions generate instruction words for directed verification scenarios.

## 9. RTL Architecture

The processor integrates the following major hardware functions:

- Program Counter management.
- Instruction fetch.
- Instruction decoding.
- Register-file access.
- ALU operation selection.
- Immediate handling.
- Data-memory access.
- Branch and jump control.
- Register writeback.
- Illegal-instruction detection.

## 10. RTL Source

The main processor implementation is identified by:

```text
riscv_single_cycle_cpu
```

The testbench instantiates the processor and checks its externally visible outputs and selected internal architectural state.

## 11. Testbench Architecture

The testbench:

- Generates a 10 ns clock period.
- Applies reset.
- Initializes instruction and data memory.
- Generates encoded instructions.
- Applies directed instruction sequences.
- Checks expected register and memory values.
- Tracks PASS and FAIL counts.
- Generates waveform output.

Testbench hierarchy accesses include:

```verilog
dut.imem[i]
dut.dmem[i]
dut.regs[i]
```

The hierarchical references are testbench-only verification mechanisms.

## 12. Verification Strategy

The self-checking regression verifies:

- Reset and PC initialization.
- Arithmetic operations.
- Logical operations.
- Immediate instructions.
- Memory read and write operations.
- Branch decisions.
- Jump operations.
- Illegal-instruction detection.
- Selected register values.
- Selected memory contents.

## 13. Test Cases

| Category | Test Scenarios |
|---|---|
| Reset | Initial PC verification |
| Arithmetic | ADD, SUB, ADDI |
| Logic | AND, OR, XOR |
| Immediate logic | ANDI, ORI, XORI |
| Memory | LW, SW |
| Branch | BEQ taken and not taken |
| Upper immediate | LUI, AUIPC |
| Jump | JAL, JALR |
| Invalid instruction | Illegal opcode detection |
| Register file | x0 and selected register values |

## 14. Simulation Results

**Cadence Xcelium / NC-Sim**

| Metric | Result |
|---|---:|
| Self-checking checks | 28 |
| PASS | 28 |
| FAIL | 0 |
| Pass rate | 100% |
| Executed non-reset cycles | 23 |
| Simulation completion | 246 ns |
| Waveform | `cpu_all_cases.vcd` |

Actual simulator summary:

```text
SELF-CHECKING REGRESSION:
checks=28 failures=0

OVERALL RESULT: PASS

Simulation complete via $finish
at time 246 NS + 0
```

## 15. Selected Functional Results

| Register / Memory | Verified Value |
|---|---:|
| x0 | 0 |
| x1 | 10 |
| x2 | 20 |
| x3 | 30 |
| x4 | 10 |
| x5 | 0 |
| x6 | 30 |
| x7 | 30 |
| x8 | 0xFFFFFFFB |
| x9 | 11 |
| x10 | 16 |
| x11 | 19 |
| x12 | 30 |
| x13 | 0 |
| x14 | 0x12345000 |
| x15 | 0x00001044 |
| x16 | 76 |
| x17 | 7 |
| x19 | 96 |
| x20 | 92 |
| x21 | 42 |
| dmem[0] | 30 |

Additional PC checks:

- Reset PC = 0.
- Invalid instruction PC = 100 (`0x64`).
- Illegal instruction flag = 1.
- PC after invalid instruction = 104 (`0x68`).

## 16. Synthesis Flow

```text
Verilog RTL
    ↓
Elaboration
    ↓
Logic Optimization
    ↓
Technology Mapping
    ↓
Standard-Cell Netlist
    ↓
Area Analysis
    ↓
Power Analysis
    ↓
Timing Analysis
```

## 17. Synthesis Configuration

| Parameter | Value |
|---|---|
| Tool | Cadence Genus 21.14-s082_1 |
| Module | `riscv_single_cycle_cpu` |
| Library | TSMC18 |
| Operating Condition | fast (balanced_tree) |
| Wireload Mode | enclosed |
| Area Mode | timing library |
| Clock Period | 10 ns |
| Clock Uncertainty | 1000 ps |
| Report Date | 29 October 2026 |

## 18. Standard-Cell Mapping and Area

| Cell Type | Instances | Reported Area |
|---|---:|---:|
| AND2X2 | 27 | 359.251 |
| AOI2BB1XL | 27 | 449.064 |
| DFFHQX1 | 1 | 53.222 |
| DFFTRX1 | 29 | 1639.915 |
| INVX1 | 2 | 13.306 |
| NAND2X1 | 1 | 9.979 |
| NOR2X1 | 1 | 9.979 |
| OAI21XL | 1 | 13.306 |
| OAI2BB2XL | 1 | 23.285 |
| **Total** | **90** | **2571.307** |

## 19. Area Analysis

| Metric | Result |
|---|---:|
| Total cell instances | 90 |
| Total cell area | 2571.307 |
| Sequential instances | 30 |
| Sequential area | 1693.138 |
| Logic instances | 58 |
| Logic area | 864.864 |
| Inverter instances | 2 |
| Inverter area | 13.306 |
| Physical cells | 0 |

Area distribution:

| Category | Area Share |
|---|---:|
| Sequential | 65.8% |
| Logic | 33.6% |
| Inverters | 0.5% |

Area units are reported as provided by Genus. They are not confirmed as µm².

## 20. Power Analysis

| Component | Reported Power |
|---|---:|
| Register | 298.351 µW |
| Logic | 14.5636 µW |
| Clock | 37.5966 µW |
| **Total** | **350.511 µW** |

Power component summary:

| Power Type | Value |
|---|---:|
| Leakage | 0.0723439 µW |
| Internal | 305.069 µW |
| Switching | 45.3694 µW |
| **Total** | **350.511 µW** |

The power report corresponds to activity frame `/stim#0/frame#0`. It is a stimulus-dependent synthesis-stage estimate, not measured silicon power.

## 21. Timing Analysis

| Parameter | Result |
|---|---:|
| Clock period | 10 ns |
| Clock uncertainty | 1000 ps |
| Setup time | 156 ps |
| Required time | 8844 ps |
| Data arrival time | 2229 ps |
| Data path delay | 2229 ps |
| Setup slack | +6615 ps |
| Setup slack in ns | +6.615 ns |
| Path status | MET |

Reported path:

```text
Startpoint: pc_reg[2]/CK
Endpoint:   pc_reg[30]/D
```

The path includes mapped combinational cells such as AND2X2, OAI21XL and INVX1.

The path appears PC-related, but its exact RTL function requires confirmation from the netlist and timing-path connectivity.

**Timing limitation:** This is a synthesis-stage wireload-based result. One reported MET path does not establish complete setup/hold closure, maximum operating frequency or post-route timing closure.

## 22. Hierarchy Analysis

Reported hierarchy:

```text
0 riscv_single_cycle_cpu
```

| Instance | Cell Count | Cell Area |
|---|---:|---:|
| `riscv_single_cycle_cpu` | 90 | 2571.307 |

The hierarchy report contains the top-level processor entry. It does not independently establish the internal functional hierarchy or physical implementation structure.

## 23. PPA Summary

| Metric | Result |
|---|---:|
| Standard-cell instances | 90 |
| Reported cell area | 2571.307 |
| Estimated total power | 350.511 µW |
| Configured clock period | 10 ns |
| Reported setup slack | +6.615 ns |
| Setup path status | MET |

## 24. Optimization Study

Potential optimization directions:

**Area**
- Review register and control-logic requirements.
- Simplify redundant combinational logic.
- Evaluate alternative datapath structures.

**Power**
- Reduce unnecessary register switching.
- Review clock load and sequential activity.
- Investigate suitable clock-enable or clock-gating strategies.

**Timing**
- Identify the actual functional critical path.
- Review PC-generation and branch-selection logic.
- Reduce combinational depth where justified.
- Evaluate fanout and cell drive strengths.

No optimization improvement is claimed without a second measured implementation.

## 25. Common Design Mistakes

- Incorrect instruction-field extraction.
- Incorrect immediate sign extension.
- Wrong ALU control decoding.
- Incorrect register writeback selection.
- Failing to preserve x0 = 0.
- Incorrect branch-target calculation.
- Incorrect JAL/JALR link address.
- Incorrect PC update priority.
- Incorrect load/store addressing.
- Incomplete illegal-instruction detection.
- Testbench sampling race conditions.
- Assuming simulation PASS proves complete ISA compliance.

## 26. Limitations

- Educational single-cycle architecture.
- Supports a selected RV32I instruction subset.
- Does not claim complete RV32I compliance.
- No pipelining or hazard-management architecture.
- No formal verification or UVM.
- Verification is not exhaustive.
- Testbench uses hierarchical references to internal DUT arrays.
- Illegal-instruction state preservation is not comprehensively established by the available checks.
- No post-route PPA or signoff claim.

## 27. Future Work

1. Expand RV32I instruction support.
2. Add independent module-level testbenches.
3. Improve architectural reference-model checking.
4. Add assertions and broader coverage.
5. Explore pipelined processor architecture.
6. Perform detailed critical-path analysis.
7. Compare alternative ALU and datapath implementations.
8. Perform physical implementation and post-route PPA analysis.

## 28. Industry Connection and GATE Relevance

**Industry applications**
- Processor datapath design.
- Embedded processor development.
- SoC integration.
- Instruction decoder and control-unit design.
- RTL design and functional verification.

**GATE concepts**
- Computer organization.
- Instruction formats.
- ALU and datapath.
- Register-transfer operations.
- Addressing modes.
- Branch and jump calculations.
- Memory operations.
- Control-unit design.
- Timing and sequential circuits.

## 29. Interview Questions

1. What is a single-cycle processor?
2. How does instruction decoding work?
3. What is the role of the program counter?
4. Explain the difference between R-type and I-type instructions.
5. How does the ALU control signal select an operation?
6. Why is register x0 always zero in RISC-V?
7. Explain the difference between BEQ and JAL.
8. How are JAL and JALR different?
9. What is the purpose of LUI and AUIPC?
10. Why does a single-cycle processor have a long clock-period requirement?
11. What determines the critical path?
12. Why does a synthesis timing result not establish post-route timing closure?

## 30. Repository Structure

Representative project organization:

```text
day30-rv32i-single-cycle-cpu/
├── README.md
├── rtl/
├── tb/
├── simulation/
│   ├── cpu_all_cases.vcd
│   └── waves.shm
├── reports/
│   ├── area/
│   ├── power/
│   └── timing/
├── synthesis/
└── docs/
```

### Final Project Status

```text
Processor RTL             ✓
Testbench                 ✓
Functional Regression     ✓ 28 PASS / 0 FAIL
Simulation Analysis       ✓
Genus Synthesis           ✓
Standard-Cell Mapping     ✓
Area Analysis             ✓
Power Analysis            ✓
Timing Analysis           ✓
PPA Documentation         ✓
Post-route Signoff        NOT CLAIMED
Complete RV32I Compliance NOT CLAIMED
```

### Author

**Omkar Kalmesh Hadapad**  
B.E. Electronics & Communication Engineering  
SDM Institute of Technology, Ujire, Karnataka

**Day 30 Complete — 32-bit RISC-V Single-Cycle CPU**

**30-Day Digital VLSI & RTL Design Project Series Completed.**

---

*Evidence policy: All documented results correspond to the available RTL, simulation and synthesis evidence. No unsupported verification, waveform, PPA or signoff claims are made.*
