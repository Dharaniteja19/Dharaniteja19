# M. Dharani Teja

I design RTL in Verilog, verify it in simulation and test it on ZedBoard. I’m looking for a **summer 2027 internship in VLSI design, FPGA implementation or RTL verification**.

B.Tech in Electronics and Communication Engineering at **IIITDM Kurnool** · Minor in Robotics and Automation · Class of 2028

[Portfolio](https://dharaniteja19.github.io/) · [Résumé (PDF)](https://dharaniteja19.github.io/Dharani-Teja-Resume.pdf) · [LinkedIn](https://www.linkedin.com/in/dharanitejamamillapally/) · [Email](mailto:dharaniteja19@gmail.com)

## RTL and FPGA projects

### [QC-LDPC decoder on ZedBoard](https://github.com/Dharaniteja19/QC-LDPC-Zedboard)

I designed the **Min/Submin logic** for a 648-bit, rate-1/2 decoder. Each outgoing message needs the smallest magnitude excluding its own input. Tracking the two smallest values and the index of the minimum lets the check node reuse one search across all outputs.

- **FPGA timing.** The 14-core design met a 7 ns clock target (142.857 MHz). Vivado reported +0.172 ns setup slack and +0.023 ns hold slack after routing.
- **Simulation.** The pipelined check node passed 20,000 test vectors. The full decoder matched the reference model on iteration count, convergence and bit errors for all 12 simulated frames.
- **Hardware.** Our team verified decoder outputs on ZedBoard and demonstrated the design to faculty.
- **ASIC timing.** The separate 45 nm decoder core had +0.394 ns setup slack and −0.243 ns hold slack after routing in Innovus. The hold violation remains open.

[Design and results](https://dharaniteja19.github.io/qc-ldpc.html) · [Vivado timing report](https://github.com/Dharaniteja19/QC-LDPC-Zedboard/blob/main/results/vivado/timing_impl.rpt) · [Simulation log](https://github.com/Dharaniteja19/QC-LDPC-Zedboard/blob/main/results/verification/pipeline_and_board.txt)

### [8-bit Harvard processor](https://github.com/Dharaniteja19/Harvard-Processor)

I co-developed the RTL for a processor with separate instruction and data memories and 32 registers. I fixed subtraction, widened the divider’s partial remainder to nine bits and corrected a testbench that read R12 before writeback.

- A 32-instruction program exercised **all 17 defined opcodes** and one reserved opcode.
- Self-checking Icarus Verilog tests covered **65,536 operand pairs per operation** for subtraction, multiplication and unsigned division.

[Architecture and results](https://dharaniteja19.github.io/harvard-processor.html) · [Verilog testbench](https://github.com/Dharaniteja19/Harvard-Processor/blob/main/tb.v)

## Other projects

- **[Analog PCB design](https://github.com/Dharaniteja19/Altium-PCB-Designs)** — I routed three two-layer boards in Altium Designer. The [PCB gallery](https://dharaniteja19.github.io/#boards) shows the battery monitor, adjustable supply and triangle-wave generator from three angles each.
- **[Monkey Guard](https://github.com/Dharaniteja19/Monkey-Guard)** — A Raspberry Pi 4 triggers an alarm after five seconds of continuous detection. The current code uses YOLOv8. The [reported 67.5% mAP at IoU 0.5](https://dharaniteja19.github.io/monkey-guard.html) applies to the earlier YOLOv5 evaluation.
- **[Eagle OS](https://github.com/Dharaniteja19/Self-replecating-web-os)** — I implemented most of this team project, a [browser desktop](https://dharaniteja19.github.io/eagle-os.html) that exports saved files and preferences in a single HTML file.

## Tools

- **RTL and verification** · Verilog, Icarus Verilog, GTKWave, Cadence SimVision
- **FPGA and ASIC** · Vivado, ZedBoard (Zynq-7000), Cadence Genus, Innovus, OpenLane, SKY130
- **Programming and automation** · C, Python, MATLAB, Linux, Git, GitHub Actions
- **Boards and embedded systems** · Altium Designer, KiCad, Raspberry Pi, ESP32, Arduino Uno
