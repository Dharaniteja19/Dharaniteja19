# M. Dharani Teja

B.Tech ECE at **IIITDM Kurnool** · Class of 2028 · Minor in Robotics and Automation

[Résumé (PDF)](https://dharaniteja19.github.io/Dharani-Teja-Resume.pdf) · [Portfolio](https://dharaniteja19.github.io/) · [LinkedIn](https://www.linkedin.com/in/dharanitejamamillapally/) · [Email me](mailto:dharaniteja19@gmail.com)

## [QC-LDPC decoder on ZedBoard](https://github.com/Dharaniteja19/QC-LDPC-Zedboard)

I designed the [Min/Submin RTL](https://github.com/Dharaniteja19/QC-LDPC-Zedboard/blob/main/rtl/pipe_cnu.v) for a **14-core, 648-bit, rate-1/2** decoder. Each check node finds the two smallest magnitudes once, then reuses them across all output lanes.

- **FPGA timing** · The design met its **7 ns target (142.857 MHz)** after routing with +0.172 ns setup and +0.023 ns hold slack. [Vivado report](https://github.com/Dharaniteja19/QC-LDPC-Zedboard/blob/main/results/vivado/timing_impl.rpt)
- **Simulation** · The pipelined check node passed 20,000 vectors. All 12 decoder frames matched the reference model on iterations, convergence and bit-error count. [Simulation log](https://github.com/Dharaniteja19/QC-LDPC-Zedboard/blob/main/results/verification/pipeline_and_board.txt)
- **Hardware** · Our team verified decoder outputs on ZedBoard and demonstrated the design to faculty.
- **ASIC timing** · Innovus reported +0.394 ns setup and −0.243 ns hold slack on the separate 45 nm core. Hold timing remains open. [Architecture and results](https://dharaniteja19.github.io/qc-ldpc.html)

## [8-bit Harvard processor](https://github.com/Dharaniteja19/Harvard-Processor)

I co-developed the Verilog RTL for a 32-register processor with separate instruction and data memories. I fixed subtraction and widened the divider’s partial remainder to **nine bits** for unsigned divisors above 127.

- A 32-instruction program exercised **all 17 defined opcodes** and one reserved opcode.
- The [self-checking Verilog testbench](https://github.com/Dharaniteja19/Harvard-Processor/blob/main/tb.v) covered **65,536 input pairs per operation** for subtraction, multiplication and unsigned division, including division by zero.

[How I traced the R12 writeback issue](https://dharaniteja19.github.io/harvard-processor.html) · [Icarus Verilog runs on GitHub Actions](https://github.com/Dharaniteja19/Harvard-Processor/actions/workflows/import.yml)

## Other projects

- [Analog PCB design](https://github.com/Dharaniteja19/Altium-PCB-Designs) · I routed [three two-layer boards](https://dharaniteja19.github.io/#boards) in Altium Designer.
- [Monkey Guard](https://github.com/Dharaniteja19/Monkey-Guard) · A Raspberry Pi 4 triggers an alert after five seconds of continuous YOLOv8 detection. The [evaluation graphs](https://dharaniteja19.github.io/monkey-guard.html) cover the earlier YOLOv5 model.
- [Eagle OS](https://github.com/Dharaniteja19/Self-replecating-web-os) · I built most of this [browser desktop](https://dharaniteja19.github.io/eagle-os.html), which saves files and preferences in a portable HTML snapshot.

## Tools

- **RTL and verification** · Verilog, Icarus Verilog, GTKWave, Cadence SimVision
- **FPGA and ASIC** · Vivado, ZedBoard (Zynq-7000), Cadence Genus, Innovus, OpenLane, SKY130
- **Programming and automation** · C, Python, MATLAB, Linux, Git, GitHub Actions
- **Boards and embedded systems** · Altium Designer, KiCad, Raspberry Pi, ESP32, Arduino Uno
