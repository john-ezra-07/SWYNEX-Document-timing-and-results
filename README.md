# SWYNEX VLSI Design Internship – Task 04
## Document Timing and Simulation Results

### 1. Project Overview

This project documents the functional simulation results, validation evidence, and timing assumptions of a digital controller designed using Verilog HDL.

The project uses fictional practice data supplied as part of the SWYNEX VLSI Design Internship Curriculum V2.

The main objective is to document simulation behaviour, compare expected and observed outputs, record validation results, and explain timing assumptions and limitations.

### 2. Tools and Technologies

- **HDL:** Verilog
- **Simulation Tool:** Xilinx Vivado Simulator (XSim)
- **Development Environment:** Xilinx Vivado
- **Data Format:** CSV
- **Documentation:** Markdown and text files
- **Operating System:** Windows

### 3. Design Description

The design module is named `logic_controller`.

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

### 4. Input Data

The project uses the supplied files:

- `practice-data.csv` – contains 16 practice records.
- `data-dictionary.csv` – describes the input fields.
- `validation-template.csv` – provides the validation record structure.

The original input files are preserved in the `original_input` directory. Working copies are maintained separately.

### 5. Simulation Methodology

The existing Task 3 Verilog design and testbench were reused as the baseline for Task 4 documentation.

The testbench performs:

1. All 16 binary input combinations.
2. A normal-input validation test.
3. An unknown-input (`X`) simulation test.
4. A high-impedance-input (`Z`) simulation test.

Expected outputs are compared with observed outputs using Verilog case equality.

### 6. Simulation Results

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

These results are carried forward from Task 3; they are not represented as a newly executed Task 4 simulation.

### 7. Timing Assumptions

| Parameter | Value |
|---|---|
| Verilog timescale | 1 ns / 1 ps |
| Simulation time resolution | 1 ps |
| Testbench checking interval | 10 ns |
| Binary test duration | 160 ns |
| Additional validation duration | 30 ns |
| Total simulation duration | 190 ns |

The controller is a combinational logic design and has no defined clock frequency.

The 10 ns interval is a testbench stimulus and observation interval. It is not a measured hardware propagation delay.

### 8. Validation

Three additional validation cases are documented:

- Normal input: expected `1`, observed `1`.
- Unknown input (`X`): expected `X`, observed `X`.
- High-impedance input (`Z`): expected `X`, observed `X`.

These tests demonstrate Verilog four-state simulation behaviour. They do not establish that the physical hardware detects or rejects invalid inputs.

### 9. Project Folder Structure

```text
VLSI_Task04/
│
├── original_input/
│   ├── data-dictionary.csv
│   ├── practice-data.csv
│   └── validation-template.csv
│
├── working_files/
│   ├── data-dictionary.csv
│   ├── practice-data.csv
│   ├── validation-template.csv
│   └── completed-validation.csv
│
├── verilog_design/
│   ├── logic_controller.v
│   └── logic_controller_tb.v
│
├── simulation/
│   ├── simulation-results.csv
│   ├── completed-validation.csv
│   ├── TASK3_simulate.log
│   └── timing-assumptions.txt
│
├── evidence/
│   ├── TASK3_CONSOLE.png
│   └── TASK3_WAVEFORM.png
│
├── report/
│   ├── SWYNEX_Task04_Report.docx
│   └── SWYNEX_Task04_Report.pdf
│
└── README.md
```

### 10. Evidence and Documentation

The project retains:

- Previous-task Vivado console screenshot.
- Previous-task simulation waveform screenshot.
- Simulation results in CSV format.
- Completed validation records.
- Vivado simulation log.
- Timing assumptions and simulation documentation.

The screenshots and simulation log are identified as Task 3 baseline evidence.

### 11. Assumptions

- The supplied practice records are fictional.
- The `expected_output` field is used as the reference for binary test cases.
- The design is treated as combinational logic.
- No clock frequency is assumed.
- The X and Z tests are interpreted according to Verilog four-state logic.

### 12. Limitations

- No physical FPGA hardware testing was performed.
- No static timing analysis (STA) or timing signoff was performed.
- No setup-time or hold-time analysis was performed.
- No physical propagation delay was measured.
- The design does not include a separate hardware input-validation circuit.
- The simulation results are based on the existing Task 3 baseline simulation.

### 13. Reproducibility

The project separates original input files, working copies, Verilog source files, simulation outputs, and evidence.

The original Task 2 and Task 3 project folders are preserved unchanged.

To reproduce the baseline simulation, open the Verilog design and testbench files in Xilinx Vivado, set `logic_controller_tb` as the simulation top module, run behavioral simulation, and inspect the console and waveform outputs.

The documented results in this Task 04 submission are retained from the Task 03 baseline. A separate Task 04 simulation run is not claimed.

---

**Project:** SWYNEX VLSI Design Internship – Curriculum V2, Task 04  
**Assignment:** Document Timing and Results  
**Project Type:** Simulated Digital Controller  
**Data Classification:** Fictional Practice Data
