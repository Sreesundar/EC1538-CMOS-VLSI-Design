# EC1538 CMOS VLSI Design

A practical laboratory record for **EC1538 – CMOS VLSI Design**, covering transistor-level CMOS circuit design, sequential circuits, memory cells, and RTL-based digital design using Verilog HDL.

This repository brings together schematic design, transient simulation, waveform verification, Verilog implementation, and testbench-based functional simulation.

## Repository Overview

The experiments are grouped into two complementary areas:

- **CMOS circuit design and simulation:** transistor-level schematic implementation and transient analysis using Synopsys Custom Compiler, PrimeWave, and PrimeSim.
- **RTL design and simulation:** Verilog HDL modules and testbenches simulated using Synopsys VCS.

## Experiments

### CMOS Schematic Design

| No. | Experiment | Key concepts | Documentation |
|---:|---|---|---|
| 01 | CMOS Inverter | PMOS/NMOS operation, voltage inversion, transient response | [Experiment 01](./exp01_CMOS%20Inverter.md) |
| 02 | CMOS AOI21 Complex Gate | Pull-up/pull-down networks, Boolean function (Y=(A+BC)') | [Experiment 02](./exp02_CMOS%20Complex%20Gate.md) |
| 03 | 2:1 CMOS Multiplexer | Data selection, complementary control, CMOS logic | [Experiment 03](./exp03_2%20to%201%20Multiplexer.md) |
| 04 | D Latch | Level-sensitive storage, sequential logic, timing behavior | [Experiment 04](./exp04_D%20Latch.md) |
| 05 | 6T SRAM Cell | Bistable storage, memory cell structure, read/write operation | [Experiment 05](./exp05_6T%20SRAM%20CELL.md) |
| 06 | 1-Bit Full Adder | Sum and carry generation, combinational arithmetic | [Experiment 06](./exp06_1%20BIT%20ADDER.md) |

### Verilog HDL Design and Simulation

| No. | Experiment | Key concepts | Documentation |
|---:|---|---|---|
| 07 | 4-Bit Ripple-Carry Adder | Full-adder chaining, carry propagation, testbench verification | [Experiment 07](./exp07_4-Bit%20Adder%20Using%20Verilog.md) |
| 08 | Booth Multiplier | Signed binary multiplication, add/subtract operations, arithmetic shifting | [Experiment 08](./exp08_booth%20mux%20using%20verilog.md) |
| 09 | 3-Bit LFSR | XOR feedback, shift registers, pseudo-random sequence generation | [Experiment 09](./exp09_3%20Bit%20LFSR%20using%20Verilog.md) |
| 10 | Scan D Flip-Flop | Scan enable, functional/scan input selection, testability | [Experiment 10](./exp10_Scan%20D%20Flip-Flop%20Using%20Using%20Verilog.md) |

## Tools and Technologies

| Tool / Technology | Purpose in this repository |
|---|---|
| **Synopsys Custom Compiler** | CMOS transistor-level schematic entry |
| **Synopsys PrimeWave** | Simulation setup and waveform visualization |
| **Synopsys PrimeSim / HSPICE** | Circuit-level transient simulation |
| **Synopsys VCS** | Verilog HDL compilation and digital simulation |
| **CMOS PDK** | Technology-specific transistor and device models |
| **Verilog HDL** | RTL description of digital circuits |
| **Linux terminal** | Compilation and simulation workflow for VCS |

> **Environment note:** CMOS simulations require a compatible process design kit (PDK) and model files. The exact technology node, supply voltage, simulator configuration, and tool version depend on the lab setup. The Verilog experiments use the VCS workflow described in their individual records.

## Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/Sreesundar/EC1538-CMOS-VLSI-Design.git
cd EC1538-CMOS-VLSI-Design
```

### 2. Browse an experiment

Open the relevant Markdown file. Depending on the experiment, it may contain the aim, required tools, theory or procedure, circuit diagrams, schematic screenshots, Verilog source, testbench, truth table, and simulation waveforms.

### 3. Run a CMOS schematic experiment

1. Open Synopsys Custom Compiler and create or select a design library linked to the required CMOS PDK.
2. Build the transistor-level schematic and configure the testbench.
3. Set up the required analysis in PrimeWave and select the supported PrimeSim simulator.
4. Run transient analysis and inspect the input/output waveforms.

### 4. Run a Verilog experiment

A typical VCS command-line flow is:

```bash
vcs -full64 design.v testbench.v -o simv
./simv
```

The exact source filenames and top-level testbench module depend on the experiment. Add waveform-dump options and open the resulting waveform file using a compatible viewer when required by your setup.

## Repository Structure

```text
EC1538-CMOS-VLSI-Design/
├── README.md
├── exp01_CMOS Inverter.md
├── exp02_CMOS Complex Gate.md
├── exp03_2 to 1 Multiplexer.md
├── exp04_D Latch.md
├── exp05_6T SRAM CELL.md
├── exp06_1 BIT ADDER.md
├── exp07_4-Bit Adder Using Verilog.md
├── exp08_booth mux using verilog.md
├── exp09_3 Bit LFSR using Verilog.md
└── exp10_Scan D Flip-Flop Using Using Verilog.md
```

## Learning Outcomes

Through these experiments, the repository provides practice with:

- Understanding CMOS inverter behavior and complementary MOS transistor networks.
- Constructing combinational CMOS logic, including complex gates and multiplexers.
- Exploring sequential circuits such as D latches, SRAM cells, and scan flip-flops.
- Designing arithmetic circuits at transistor and RTL levels.
- Writing Verilog modules and testbenches for functional verification.
- Running circuit-level and RTL-level simulations and interpreting waveforms.

## Notes

- These files are educational laboratory records. Verify circuit connections, device models, signal timing, and expected behavior before using a design in another project.
- Simulation results depend on the selected PDK, model files, supply voltage, simulator settings, and testbench stimuli.
- Some individual experiment pages may contain inherited template text or result descriptions that should be reviewed and corrected as the lab records are refined.
- This repository documents the experiments and their available evidence; it is not a packaged PDK, complete Synopsys project library, or sign-off-ready ASIC design flow.

---

**Course:** EC1538 – CMOS VLSI Design  
**Repository:** [Sreesundar/EC1538-CMOS-VLSI-Design](https://github.com/Sreesundar/EC1538-CMOS-VLSI-Design)
