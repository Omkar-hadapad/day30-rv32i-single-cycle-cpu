# DAY 30 — MINI RISC-V SINGLE-CYCLE CPU

## Design, Functional Verification and ASIC Synthesis Analysis using Verilog HDL

---

## 1. Project Overview

Day 30 marks the completion of the 30-project Digital VLSI and RTL Design learning series.

This project focuses on designing and verifying an educational **32-bit RISC-V single-cycle CPU subset** using Verilog HDL.

The processor executes supported instructions through a single-cycle execution model. A scenario-based, self-checking testbench verifies arithmetic operations, logical operations, memory access, branches, jumps, upper-immediate instructions and illegal instruction detection.

The design was simulated using Cadence Xcelium and synthesized using Cadence Genus.

The project also includes synthesis-level area, power and timing analysis.

## 2. Project Objective

The primary objectives are:

- Understand the architecture of a RISC-V processor.
- Design a single-cycle processor using synthesizable Verilog RTL.
- Implement instruction execution and control-flow operations.
- Understand the datapath and control-path relationship.
- Verify processor functionality using a self-checking testbench.
- Analyse simulation waveforms using Cadence tools.
- Perform RTL synthesis using Cadence Genus.
- Examine standard-cell mapping and area distribution.
- Analyse estimated power consumption and timing performance.
- Understand the relationship between RTL architecture and ASIC PPA.

## 3. Problem Statement

Design a simplified single-cycle RISC-V processor capable of executing a defined subset of RV32I instructions.

The processor must support basic arithmetic and logical operations, immediate operations, load/store operations, conditional branching, jump instructions and illegal instruction detection.

Each supported instruction is executed within one processor clock cycle.

A self-checking verification environment must validate the expected architectural results.

## 4. Architecture Specification

| Parameter               | Specification                  |
| ----------------------- | ------------------------------ |
| Processor architecture  | RISC-V                         |
| ISA subset              | RV32I subset                   |
| Datapath width          | 32 bits                        |
| Instruction width       | 32 bits                        |
| Register width          | 32 bits                        |
| Architectural registers | x0–x31                         |
| x0                      | Hardwired zero                 |
| Execution model         | Single-cycle                   |
| Instruction memory      | 64 words in the testbench      |
| Data memory             | 64 words in the testbench      |
| Instruction alignment   | 4 bytes                        |
| RTL language            | Verilog                        |
| Verification            | Self-checking testbench        |
| Simulation              | Cadence Xcelium                |
| Synthesis               | Cadence Genus                  |
| Standard-cell library   | TSMC 180 nm library (`tsmc18`) |

**Scope clarification:** This project implements an educational RV32I subset. It should not be considered a complete implementation of every mandatory RV32I instruction and exception requirement.

## 5. Instruction Support

The testbench exercises the following instruction categories.

| Category             | Instructions    | Verification |
| -------------------- | --------------- | ------------ |
| Register arithmetic  | ADD, SUB        | Yes          |
| Register logic       | AND, OR, XOR    | Yes          |
| Immediate arithmetic | ADDI            | Yes          |
| Immediate logic      | ANDI, ORI, XORI | Yes          |
| Load                 | LW              | Yes          |
| Store                | SW              | Yes          |
| Conditional branch   | BEQ             | Yes          |
| Upper immediate      | LUI, AUIPC      | Yes          |
| Direct jump          | JAL             | Yes          |
| Indirect jump        | JALR            | Yes          |
| Illegal instruction  | Invalid opcode  | Yes          |

Other RV32I instructions are outside the demonstrated test coverage.

## 6. Processor Architecture

The processor follows a single-cycle execution model.

A conceptual datapath consists of:

1. Program counter (PC).
2. Instruction memory.
3. Instruction decode and control logic.
4. Register file.
5. Arithmetic and logic unit.
6. Immediate generation.
7. Branch and jump target calculation.
8. Data memory.
9. Result selection and register writeback.
10. Illegal instruction detection.

The actual internal implementation should be correlated with the submitted processor RTL.

## 7. Conceptual Block Diagram

```text
                 +------------------+
                 |   Program Counter|
                 +---------+--------+
                           |
                           v
                 +------------------+
                 | Instruction Memory|
                 +---------+--------+
                           |
                           v
                 +------------------+
                 | Instruction      |
                 | Decode / Control |
                 +---------+--------+
                           |
                           v
                 +------------------+
                 |   Register File  |
                 +---------+--------+
                           |
                           v
                 +------------------+
                 |       ALU        |
                 +---------+--------+
                           |
              +------------+------------+
              |                         |
              v                         v
       +-------------+           +-------------+
       | Data Memory |           | Result / PC |
       | Load / Store|           | Selection   |
       +------+------+           +------+------+
              |                         |
              +------------+------------+
                           |
                           v
                 +------------------+
                 | Register Writeback|
                 +------------------+
```

*Conceptual illustration; exact datapath connections and control implementation depend on the processor RTL.*

## 8. RTL Design

The processor is implemented using Verilog HDL.

The design uses a 32-bit instruction interface and exposes the following top-level signals through the testbench:

| Signal              | Direction | Width | Function                      |
| ------------------- | --------- | ----: | ----------------------------- |
| clk                 | Input     |     1 | Processor clock               |
| reset               | Input     |     1 | Reset control                 |
| pc                  | Output    |    32 | Program counter               |
| instruction         | Output    |    32 | Current instruction           |
| illegal_instruction | Output    |     1 | Illegal instruction indicator |

The testbench also accesses the internal memories and register array hierarchically:

```verilog
dut.imem[i]
dut.dmem[i]
dut.regs[i]
```

This is used to initialize program contents and inspect architectural results.

## 9. Instruction Encoding

The testbench includes functions to generate RISC-V instruction formats.

| Function | Instruction format |
| -------- | ------------------ |
| `enc_r`  | R-type             |
| `enc_i`  | I-type             |
| `enc_s`  | S-type             |
| `enc_b`  | B-type             |
| `enc_u`  | U-type             |
| `enc_j`  | J-type             |

These functions construct instruction words from their respective opcode, register, function and immediate fields.

This approach keeps the test scenarios readable and makes instruction-level verification easier.

## 10. Testbench Architecture

Testbench module:

```verilog
tb_riscv_single_cycle_cpu_all_cases
```

The testbench uses:

- Clock generation.
- Reset initialization.
- Instruction-memory initialization.
- Data-memory initialization.
- Scenario-based instruction execution.
- Expected-value comparisons.
- PASS and FAIL counters.
- Illegal instruction monitoring.
- VCD waveform dumping.

The comparison task uses case inequality (`!==`) to detect mismatches, including unknown values.

## 11. Verification Scenarios

The regression verifies the following scenarios.

### Scenario 1 – Register ALU operations

- ADD
- SUB
- AND
- OR
- XOR

### Scenario 2 – Immediate ALU operations

- ADDI
- ANDI
- ORI
- XORI
- Negative immediate handling

### Scenario 3 – Memory operations

- SW
- LW
- Data-memory verification

### Scenario 4 – Branch operations

- BEQ taken
- BEQ not taken
- Verification of skipped instructions

### Scenario 5 – Upper-immediate operations

- LUI
- AUIPC

### Scenario 6 – Jump operations

- JAL
- JALR
- Link-address verification
- Jump-target verification

### Scenario 7 – Illegal instruction

- Invalid opcode detection
- Illegal instruction output verification
- PC progression after the invalid instruction

### Scenario 8 – Register-zero verification

- x0 remains zero.

## 12. Simulation Environment

**Simulator:** Cadence Xcelium / NC-Sim

**Waveform formats:**

- VCD: `cpu_all_cases.vcd`
- SHM: `waves.shm`

The testbench generates waveforms for inspection using GTKWave or Cadence SimVision.

Simulation command sequence used in NC-Sim:

```tcl
database -open waves -into waves.shm -default

probe -create -shm \
tb_riscv_single_cycle_cpu_all_cases.checks \
tb_riscv_single_cycle_cpu_all_cases.clk \
tb_riscv_single_cycle_cpu_all_cases.cycles \
tb_riscv_single_cycle_cpu_all_cases.errors \
tb_riscv_single_cycle_cpu_all_cases.illegal_instruction \
tb_riscv_single_cycle_cpu_all_cases.illegal_seen \
tb_riscv_single_cycle_cpu_all_cases.instruction \
tb_riscv_single_cycle_cpu_all_cases.pc \
tb_riscv_single_cycle_cpu_all_cases.reset

run
```

## 13. Functional Verification Results

**Actual Cadence Xcelium simulation result:**

```text
SELF-CHECKING REGRESSION:
checks=28 failures=0

OVERALL RESULT: PASS

Waveform: cpu_all_cases.vcd
```

| Verification metric | Result |
| ------------------- | -----: |
| Total checks        |     28 |
| Passed checks       |     28 |
| Failed checks       |      0 |
| Pass percentage     |   100% |
| Failure percentage  |     0% |
| Executed cycles     |     23 |
| Overall result      |   PASS |

Pass percentage:

[
\text{Pass Rate}=\frac{28}{28}\times100
]

[
\boxed{\text{Pass Rate}=100%}
]

## 14. Selected Register Verification Results

| Register | Expected value | Actual value | Status |
| -------- | -------------: | -----------: | ------ |
| x1       |             10 |           10 | PASS   |
| x2       |             20 |           20 | PASS   |
| x3       |             30 |           30 | PASS   |
| x4       |             10 |           10 | PASS   |
| x5       |              0 |            0 | PASS   |
| x6       |             30 |           30 | PASS   |
| x7       |             30 |           30 | PASS   |
| x8       |       FFFFFFFB |     FFFFFFFB | PASS   |
| x9       |             11 |           11 | PASS   |
| x10      |             16 |           16 | PASS   |
| x11      |             19 |           19 | PASS   |
| x12      |             30 |           30 | PASS   |
| x13      |              0 |            0 | PASS   |
| x14      |       12345000 |     12345000 | PASS   |
| x15      |       00001044 |     00001044 | PASS   |
| x16      |             76 |           76 | PASS   |
| x17      |              7 |            7 | PASS   |
| x19      |             96 |           96 | PASS   |
| x20      |             92 |           92 | PASS   |
| x21      |             42 |           42 | PASS   |

Additional checks verify:

- Reset PC = 0.
- Invalid instruction PC = 100.
- Illegal instruction flag = 1.
- Final PC = 104.
- Data memory word 0 = 30.
- x0 = 0.
- Executed cycles = 23.

## 15. Debugging and Verification Observations

The regression successfully validates the expected results for the implemented scenarios.

Important observations:

1. The branch-taken scenario skips the intended instruction.
2. The not-taken branch continues normal sequential execution.
3. JAL stores the correct link address.
4. JALR calculates the expected target and link address.
5. Negative immediate handling produces the expected two's-complement result.
6. Illegal instruction detection is asserted for the invalid opcode.
7. The x0 register reads as zero.

**Verification limitation:** The current regression is scenario-based. It does not establish exhaustive ISA compliance, complete functional coverage or preservation of every architectural state element after an illegal instruction.

## 16. Synthesis Environment

**Synthesis tool:** Cadence Genus

**Version:** 21.14-s082_1

**Technology library:** TSMC 180 nm (`tsmc18`)

**Operating condition:** `fast (balanced_tree)`

**Wireload mode:** `enclosed`

**Area mode:** Timing library

## 17. Standard-Cell Mapping Results

The Genus synthesis report contains 90 mapped standard-cell instances.

| Standard cell | Instances |         Area |
| ------------- | --------: | -----------: |
| AND2X2        |        27 |      359.251 |
| AOI2BB1XL     |        27 |      449.064 |
| DFFHQX1       |         1 |       53.222 |
| DFFTRX1       |        29 |     1639.915 |
| INVX1         |         2 |       13.306 |
| NAND2X1       |         1 |        9.979 |
| NOR2X1        |         1 |        9.979 |
| OAI21XL       |         1 |       13.306 |
| OAI2BB2XL     |         1 |       23.285 |
| **Total**     |    **90** | **2571.307** |

## 18. Area Analysis

### Overall area

| Parameter           |   Result |
| ------------------- | -------: |
| Total instances     |       90 |
| Total cell area     | 2571.307 |
| Net area            |    0.000 |
| Total reported area | 2571.307 |

The report does not explicitly state a physical area unit. Therefore, the value is retained in the reported library-area units.

### Area distribution

| Category       | Instances |         Area | Percentage |
| -------------- | --------: | -----------: | ---------: |
| Sequential     |        30 |     1693.138 |      65.8% |
| Inverter       |         2 |       13.306 |       0.5% |
| Logic          |        58 |      864.864 |      33.6% |
| Physical cells |         0 |        0.000 |       0.0% |
| **Total**      |    **90** | **2571.307** |   **100%** |

### Area observation

Sequential cells account for the largest portion of the mapped area.

This indicates that the flip-flop implementation is a significant area contributor in the synthesized design.

## 19. Power Analysis

The Genus power report provides the following estimated power values.

### Total power

[
P\_{\text{total}}=3.50511\times10^{-4}\ W
]

[
\boxed{P\_{\text{total}}=350.511\ \mu W}
]

### Power distribution

| Category  |          Power | Percentage |
| --------- | -------------: | ---------: |
| Register  |     298.351 µW |     85.12% |
| Clock     |     37.5966 µW |     10.73% |
| Logic     |     14.5636 µW |      4.15% |
| Memory    |           0 µW |         0% |
| Latch     |           0 µW |         0% |
| **Total** | **350.511 µW** |   **100%** |

### Power component distribution

| Component |        Power | Percentage |
| --------- | -----------: | ---------: |
| Internal  |   305.069 µW |     87.04% |
| Switching |   45.3694 µW |     12.94% |
| Leakage   | 0.0723439 µW |      0.02% |

### Power observation

The register category is the dominant power contributor.

Potential optimization areas include:

- Reducing unnecessary register updates.
- Reviewing sequential logic activity.
- Evaluating clock-gating opportunities.
- Reducing unnecessary switching activity.

The power result is associated with the reported simulation database frame and should not be interpreted as workload-independent average power.

## 20. Timing Analysis

### Genus timing report

| Parameter                  |    Result |
| -------------------------- | --------: |
| Clock period               | 10,000 ps |
| Configured clock frequency |   100 MHz |
| Data path delay            |   2229 ps |
| Required time              |   8844 ps |
| Arrival time               |   2229 ps |
| Setup time                 |    156 ps |
| Clock uncertainty          |   1000 ps |
| Setup slack                |  +6615 ps |

### Slack calculation

[
Slack=T\_{\text{required}}-T\_{\text{arrival}}
]

[
\=8844-2229
]

[
\boxed{Slack=6615\ ps=6.615\ ns}
]

The reported setup path has positive slack and therefore meets its reported setup requirement.

### Timing observation

The reported path starts at:

```text
pc_reg[2]/CK
```

and ends at:

```text
pc_reg[30]/D
```

The path contains multiple AND2X2 cells followed by OAI21XL and INVX1 cells.

This suggests a PC-related combinational logic path, but its exact RTL function should be confirmed using the synthesized netlist.

**Important:** The 100 MHz value is the configured clock frequency, not a demonstrated maximum operating frequency. This synthesis timing result does not establish post-route timing closure.

## 21. Hierarchy Analysis

The Genus hierarchy report shows:

```text
0 riscv_single_cycle_cpu
```

The hierarchical area report shows:

| Parameter          |                              Result |
| ------------------ | ----------------------------------: |
| Top-level instance |              riscv_single_cycle_cpu |
| Cell count         |                                  90 |
| Cell area          |                            2571.307 |
| Net area           |                               0.000 |
| Total area         |                            2571.307 |
| Wireload           | Default technology-library wireload |

Only the top-level hierarchy entry is shown in the supplied report. This alone does not prove that the original RTL had no submodules or that synthesis flattened every internal hierarchy.

## 22. Combined PPA Summary

| Metric                  | Reported result |
| ----------------------- | --------------: |
| Standard-cell instances |              90 |
| Sequential cells        |              30 |
| Cell area               |        2571.307 |
| Estimated total power   |      350.511 µW |
| Setup slack             |       +6.615 ns |
| Configured clock        |         100 MHz |
| Functional checks       |              28 |
| Functional failures     |               0 |

These are synthesis-stage PPA results and functional simulation results.

No post-placement or post-route PPA result is claimed.

## 23. Optimization Opportunities

Potential areas for future optimization include:

### Area optimization

- Review register count and width.
- Investigate redundant logic.
- Examine repeated AND2X2 and AOI2BB1XL structures.
- Evaluate alternative logic implementations.

### Power optimization

- Review register switching activity.
- Investigate unnecessary state updates.
- Evaluate clock-gating opportunities.
- Analyse switching activity across multiple workloads.

### Timing optimization

- Inspect the complete critical-path report.
- Analyse PC-related combinational logic.
- Evaluate alternative adder architectures if the RTL confirms an adder-related bottleneck.
- Review logic depth and fanout.

No optimization improvement is claimed because no before-and-after optimization experiment has been reported.

## 24. Design Limitations

The current implementation and evidence have the following limitations:

1. The processor implements an educational RV32I subset, not the complete RV32I ISA.
2. The provided testbench exercises selected instructions and scenarios rather than exhaustive ISA compliance.
3. The regression does not establish complete architectural-state preservation after illegal instructions.
4. The testbench accesses internal DUT memories and registers hierarchically.
5. The reported area is a synthesis cell-area value, not core or floorplan area.
6. The power estimate is tied to the reported activity frame.
7. The timing result is from synthesis with a wireload model.
8. Post-placement and post-route timing and PPA are not demonstrated.
9. No power or area optimization comparison has been performed.

## 25. Future Improvements

Possible future extensions:

- Expand instruction support toward complete RV32I compliance.
- Add SLT, SLTU and shift instructions.
- Support additional load and store widths.
- Verify all conditional branch types.
- Add more comprehensive illegal-instruction and exception testing.
- Develop a reference-model-based architectural scoreboard.
- Add randomized instruction sequences.
- Improve verification coverage.
- Perform placement and clock-tree synthesis.
- Analyse post-route timing and power.
- Compare alternative datapath and control architectures.
- Explore a five-stage pipelined RISC-V processor.

## 26. Tools and Technologies

| Tool / Technology   | Application                       |
| ------------------- | --------------------------------- |
| Verilog HDL         | RTL design                        |
| Cadence Xcelium     | Functional simulation             |
| NC-Sim              | Simulation command environment    |
| Cadence SimVision   | Waveform inspection               |
| GTKWave             | VCD waveform inspection           |
| Cadence Genus       | Logic synthesis                   |
| TSMC 180 nm library | Standard-cell mapping             |
| Git                 | Version control                   |
| GitHub              | Project hosting and documentation |

## 27. Industry Relevance

This project demonstrates foundational concepts used in processor and digital IC development.

Relevant engineering areas include:

- RTL Design Engineering
- Digital Design Engineering
- ASIC Design
- Functional Verification
- Processor Microarchitecture
- Logic Synthesis
- Timing Analysis
- Power and Area Analysis

The project provides practical exposure to the relationship between processor architecture, RTL implementation, functional verification and synthesis reports.

## 28. Key Learning Outcomes

Through this project, the following concepts were practised:

- RISC-V instruction formats.
- Single-cycle processor execution.
- Program-counter update and control flow.
- Arithmetic and logical operations.
- Immediate generation and handling.
- Register-file operation.
- Load/store execution.
- Branch and jump behaviour.
- Illegal instruction detection.
- Self-checking testbench development.
- Simulation debugging.
- Standard-cell mapping.
- Area and power report interpretation.
- Setup timing and slack analysis.
- Synthesis-stage PPA evaluation.

## 29. Repository Structure

Recommended repository organisation:

```text
day30-rv32i-single-cycle-cpu/
│
├── README.md
│
├── rtl/
│   └── riscv_single_cycle_cpu.v
│
├── tb/
│   └── day30_tb.v
│
├── simulation/
│   ├── simulation_log.txt
│   ├── cpu_all_cases.vcd
│   └── waveform/
│
├── synthesis/
│   ├── area_report.rpt
│   ├── power_report.rpt
│   ├── timing_report.rpt
│   ├── hierarchy_report.rpt
│   └── cell_mapping_report.rpt
│
├── images/
│   ├── simulation_result.png
│   ├── waveform.png
│   ├── area_report.png
│   ├── power_report.png
│   └── timing_report.png
│
└── .gitignore
```

Only include files that are actually present. Do not upload proprietary PDK files, restricted technology data, license files or credentials.

## 30. Final Project Summary

**Day 30 – Mini RISC-V Single-Cycle CPU**

This project concludes the 30-project Digital VLSI and RTL Design series with an educational RISC-V processor implementation.

The design was verified using a scenario-based self-checking testbench in Cadence Xcelium.

The actual simulation transcript confirmed:

```text
TOTAL CHECKS : 28
PASSED       : 28
FAILED       : 0

OVERALL RESULT: PASS
```

Cadence Genus synthesis reports provided the following results:

```text
CELL INSTANCES : 90
CELL AREA      : 2571.307
TOTAL POWER    : 350.511 µW
SETUP SLACK    : +6.615 ns
CLOCK PERIOD   : 10 ns
```

The project demonstrates the complete educational flow:

```text
ARCHITECTURE
     |
     v
VERILOG RTL DESIGN
     |
     v
SELF-CHECKING TESTBENCH
     |
     v
CADENCE XCELIUM SIMULATION
     |
     v
FUNCTIONAL VERIFICATION
     |
     v
CADENCE GENUS SYNTHESIS
     |
     v
STANDARD-CELL MAPPING
     |
     v
AREA / POWER / TIMING ANALYSIS
     |
     v
TECHNICAL DOCUMENTATION
```

**The primary objective was not simply to write processor RTL, but to understand how a processor specification becomes synthesizable hardware and how that hardware is verified and evaluated through ASIC design tools.**

---

### Project Information

**Series:** #OmkarDigitalVLSI30
**Project:** Day 30 – Mini RISC-V Single-Cycle CPU
**Language:** Verilog HDL
**Simulation:** Cadence Xcelium
**Synthesis:** Cadence Genus
**Technology:** TSMC 180 nm standard-cell library

**Functional verification:** 28 PASS / 0 FAIL

**GitHub:**
[https://github.com/Omkar-hadapad/day30-rv32i-single-cycle-cpu](https://github.com/Omkar-hadapad/day30-rv32i-single-cycle-cpu)

\#Verilog #RISC-V #RV32I #RTLDesign #DigitalVLSI #ASICDesign #Cadence #Xcelium #Genus #FunctionalVerification #Synthesis #PPA #OmkarDigitalVLSI30
