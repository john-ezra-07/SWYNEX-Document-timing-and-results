# SWYNEX VLSI Design Internship – Task 04
## Document Timing and Simulation Results

### 1. Project Overview

This project documents the functional simulation results, validation evidence, and timing assumptions of a digital controller designed using Verilog HDL.

The project uses fictional practice data supplied as part of the SWYNEX VLSI Design Internship Curriculum V2.

The objective is to document simulation behaviour, compare expected and observed outputs, record validation results, and explain timing assumptions and limitations.

### 2. Tools and Technologies

- **HDL:** Verilog
- **Simulation Tool:** Xilinx Vivado Simulator (XSim)
- **Development Environment:** Xilinx Vivado
- **Data Format:** CSV
- **Documentation:** Markdown, Word and PDF
- **Operating System:** Windows

### 3. Design Description

The Verilog module is named `logic_controller`.

**Inputs:**
- `reset`
- `enable`
- `input_a`
- `input_b`

**Output:**
- `output_y`

**Boolean Expression:**

```verilog
assign output_y = (~reset) & enable & input_a & input_b;
```

The output becomes HIGH only when:

- `reset = 0`
- `enable = 1`
- `input_a = 1`
- `input_b = 1`

For all other binary input combinations, the output remains LOW.

### 4. Simulation Methodology

The existing Task 3 Verilog design and testbench were reused as the baseline for Task 04 documentation.

The testbench covers:
- All 16 binary input combinations.
- One normal-input validation case.
- One unknown-input (`X`) test.
- One high-impedance-input (`Z`) test.

Expected and observed outputs are compared using Verilog case equality.

### 5. Simulation Results

The existing baseline Vivado simulation log reports:

| Test Category | Passed | Failed |
|---|---:|---:|
| Binary input combinations | 16 | 0 |
| Normal input | 1 | 0 |
| Unknown input (X) | 1 | 0 |
| High-impedance input (Z) | 1 | 0 |
| **Total** | **19** | **0** |

**Overall baseline simulation result: PASS**

The simulation completed at 190 ns.

*These results are carried forward from Task 3. They are not represented as a newly executed Task 4 simulation.*

### 6. Timing Assumptions

| Parameter | Value |
|---|---|
| Verilog timescale | 1 ns / 1 ps |
| Simulation time resolution | 1 ps |
| Testbench checking interval | 10 ns |
| Binary test duration | 160 ns |
| Additional validation duration | 30 ns |
| Total simulation duration | 190 ns |

The controller is a combinational logic design and has no defined clock frequency.

The 10 ns interval represents the testbench stimulus and observation interval. It is not a measured hardware propagation delay.

### 7. Validation

Three additional validation cases are documented:

| Validation Case | Expected | Observed |
|---|---|---|
| Normal input | 1 | 1 |
| Unknown input (X) | X | X |
| High-impedance input (Z) | X | X |

These cases demonstrate Verilog four-state simulation behaviour. They do not establish physical hardware input-fault detection.

### 8. Project Folder Structure

```text
VLSI_Task04/
│
├── original_input/
│   ├── data-dictionary.csv
│   ├── practice-data.csv
│   └── validation-template.csv
│
├── working_files/
│   ├── completed-validation.csv
│   ├── data-dictionary.csv
│   ├── practice-data.csv
│   └── validation-template.csv
│
├── verilog_design/
│   ├── logic_controller.v
│   └── logic_controller_tb.v
│
├── simulation/
│   ├── simulation-results.csv
│   ├── validation-evidence.csv
│   ├── TASK3_simulate.log
│   └── timing-assumptions.txt
│
├── evidence/
│   ├── CONSOLE.png
│   └── WAVEFORM_.png
│
├── report/
│   ├── Task04_Simulation_Report.docx
│   └── Task04_Simulation_Report.pdf
│
└── README.md
```

### 9. Evidence and Documentation

The repository contains:

- Previous-task Vivado console screenshot.
- Previous-task simulation waveform screenshot.
- Simulation results in CSV format.
- Completed validation records.
- Vivado simulation log.
- Timing assumptions and documentation.
- Task 04 simulation report in Word and PDF formats.

The screenshots and simulation log are identified as Task 3 baseline evidence.

### 10. Assumptions

- The supplied practice records are fictional.
- The `expected_output` field is used as the reference for binary test cases.
- The design is treated as combinational logic.
- No clock frequency is assumed.
- X and Z tests are interpreted according to Verilog four-state logic.

### 11. Limitations

- No physical FPGA hardware testing was performed.
- No static timing analysis (STA) or timing signoff was performed.
- No setup-time or hold-time analysis was performed.
- No physical propagation delay was measured.
- The design does not include a separate hardware input-validation circuit.
- The simulation results are based on the existing Task 3 baseline simulation.

### 12. Reproducibility

To reproduce the baseline simulation:

1. Open Xilinx Vivado.
2. Open the Verilog design and testbench files.
3. Set `logic_controller_tb` as the simulation top module.
4. Run behavioral simulation.
5. Inspect the console output and waveform results.

The original input files, working copies, Verilog source files, simulation outputs, and evidence are maintained in separate folders.

The original Task 2 and Task 3 project folders are preserved unchanged.

**Note:** The documented results in this Task 04 submission are retained from the Task 03 baseline. A separate Task 04 simulation run is not claimed.

---

**Project:** SWYNEX VLSI Design Internship – Curriculum V2, Task 04  
**Assignment:** Document Timing and Results  
**Project Type:** Simulated Digital Controller  
**Data Classification:** Fictional Practice Data
