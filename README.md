SWYNEX VLSI Internship - Task 04
Document Timing and Results
1. Project Overview
This project documents the functional simulation results and timing assumptions
of a fictional digital controller practice design.
2. Tools Used
Verilog HDL
Xilinx Vivado Simulator (XSim)
Windows PowerShell
CSV files for input records and validation documentation
3. Input Files
The original input files are stored in original_input:
practice-data.csv
data-dictionary.csv
validation-template.csv
The original files are preserved unchanged. Working copies are stored in
working_files.
4. Design
The design module is logic_controller.
Boolean expression:
output_y = (~reset) & enable & input_a & input_b
The output becomes 1 only when reset is 0 and enable, input_a and input_b
are all 1.
5. Simulation Workflow
Review the supplied practice data and data dictionary.
Reuse the verified Task 3 Verilog design and testbench.
Apply all 16 binary input combinations.
Perform three additional four-state logic checks.
Compare expected and observed outputs.
Preserve the simulation log, waveform and console evidence.
Document timing assumptions and limitations.
6. Results
The existing Task 3 baseline simulation reports:
Binary input tests: 16 passed.
Additional validation tests: 3 passed.
Total tests: 19.
Failed tests: 0.
Simulation completion time: 190 ns.
These are reused baseline results, not a newly executed Task 4 simulation.
7. Timing Assumptions
Verilog timescale: 1ns / 1ps.
Simulator time resolution: 1 ps.
Testbench observation interval: 10 ns per test.
Total simulation duration: 190 ns.
The design is combinational and has no defined clock frequency.
The testbench interval is not a measured propagation delay.
8. Assumptions
Input values are interpreted as binary values for the 16 practice records.
The supplied expected_output field is used as the reference.
The additional X and Z checks demonstrate Verilog four-state simulation
behaviour.
9. Limitations
No physical FPGA hardware measurement was performed.
No static timing analysis or timing signoff was performed.
No setup-time or hold-time verification was performed.
The design does not contain a separate circuit for rejecting X or Z inputs.
The practice records are fictional and are not real client data.
10. Evidence
The evidence folder contains the previous-task console and waveform screenshots.
The simulation folder contains the previous simulation log, results and
timing assumptions.
11. Reproducibility
The original input files, copied Verilog sources, test results and supporting
evidence are retained in separate folders. Task 2 and Task 3 source folders
remain unchanged.
