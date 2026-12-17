<p align="center"><img width="100%" src="https://capsule-render.vercel.app/api?type=waving&color=0:0D274A,55:155E75,100:14B8A6&height=185&section=header&text=M.Dharani%20Teja&fontSize=52&fontColor=ffffff&fontAlignY=38&animation=fadeIn" alt="M.Dharani Teja" /></p>
<p align="center"><img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=23&duration=2600&pause=1700&color=0DAB9E&center=true&vCenter=true&repeat=true&width=550&height=48&lines=Digital+design+in+Verilog;FPGA+implementation+on+ZedBoard;ASIC+design+from+RTL+to+GDSII;Embedded+systems+and+PCB+design" width="550" alt="Digital design, FPGA implementation, ASIC design and embedded systems" /><br>Electronics &amp; Communication Engineering at IIITDM Kurnool</p>
<p align="center"><a href="https://dharaniteja19.github.io/">Portfolio</a> &nbsp; / &nbsp; <a href="https://dharaniteja19.github.io/Dharani-Teja-Resume.pdf">Resume</a> &nbsp; / &nbsp; <a href="#design-flow">Design flow</a> &nbsp; / &nbsp; <a href="#qc-ldpc-decoder">Featured projects</a> &nbsp; / &nbsp; <a href="https://github.com/Dharaniteja19?tab=repositories">All repositories ↗</a></p>

I write Verilog, inspect waveforms and test circuits on a ZedBoard. One question I like to explore is where to put a pipeline register to shorten a critical path, and what that extra cycle costs in latency.

<p align="center"><img src="https://skillicons.dev/icons?i=c,cpp,python,raspberrypi,arduino,matlab,opencv,pytorch,linux,git,docker,vscode&perline=6" alt="C, C++, Python, Raspberry Pi, Arduino, MATLAB, OpenCV, PyTorch, Linux, Git, Docker and VS Code" width="310" /></p>

## Design flow

<details>
<summary><strong>01 &nbsp; RTL and verification</strong> &nbsp; · &nbsp; Verilog, Icarus Verilog, GTKWave</summary>

I start with a testbench and compare expected outputs with the waveform. For a pipelined design, I check which clock edge produces the first valid result and whether the data stays aligned with its valid signal.

</details>
<details>
<summary><strong>02 &nbsp; FPGA implementation</strong> &nbsp; · &nbsp; Vivado, ZedBoard, Zynq-7000</summary>

I map ports to board pins, constrain the clock and review timing after routing. On the board, I use switches and LEDs to compare hardware behavior with simulation.

</details>
<details>
<summary><strong>03 &nbsp; ASIC design</strong> &nbsp; · &nbsp; Genus, Innovus, OpenLane, SKY130</summary>

I use Cadence Genus for synthesis and Innovus for physical design. I also work with OpenLane and SKY130 to follow a design from RTL to GDSII and compare timing before and after routing.

</details>
<details>
<summary><strong>04 &nbsp; Embedded systems and PCBs</strong> &nbsp; · &nbsp; Raspberry Pi, ESP32, KiCad, Altium Designer</summary>

I prototype sensor and camera interfaces, then check power connections, pin assignments and component footprints when moving a circuit onto a PCB.

</details>

## QC-LDPC decoder

**Digital communications** &nbsp; · &nbsp; `Verilog` `ZedBoard` `Vivado`

A 648-bit, rate-1/2 decoder with 14 cores running at 142.857 MHz on FPGA. I worked on the check node unit, which finds the two smallest input magnitudes for each message update.

[View project ↗](https://github.com/Dharaniteja19/QC-LDPC-Zedboard) &nbsp; · &nbsp; [Case study](https://dharaniteja19.github.io/qc-ldpc.html)

[Verilog testbenches](https://github.com/Dharaniteja19/QC-LDPC-Zedboard/tree/main/tb)

## Monkey Guard

**Embedded vision** &nbsp; · &nbsp; `Raspberry Pi 4` `YOLOv8` `OpenCV`

A camera monitors an area for monkeys. To filter out brief detections, the default configuration waits for **five continuous seconds** before sounding an alarm.

[View project ↗](https://github.com/Dharaniteja19/Monkey-Guard) &nbsp; · &nbsp; [Hardware diagram](https://github.com/Dharaniteja19/Monkey-Guard#system-architecture) &nbsp; · &nbsp; [Detection code](https://github.com/Dharaniteja19/Monkey-Guard/blob/main/Final_detect.py)

<details>
<summary><strong>Test the logic</strong> &nbsp; · &nbsp; What happens if the monkey leaves after 8 seconds?</summary>

| Elapsed time | Camera | Alarm |
| --- | --- | --- |
| 0 s | First detection | Silent |
| 5 s | Continuous detection confirmed | Starts |
| 8 s | Monkey leaves the frame | Stops |

The alarm sounds for **3 seconds** in this example. The default limit is 25 seconds. A frame without the target stops playback and resets the timer. [See the timing tests](https://github.com/Dharaniteja19/Monkey-Guard/blob/main/test_alert.py) for the reset and timeout cases.

</details>

---

**Web development forks** &nbsp; · &nbsp; [Starliners team exercises](https://github.com/Dharaniteja19/Startliners-WEB-dev) &nbsp; · &nbsp; [React blog frontend](https://github.com/Dharaniteja19/Headless-CMS-Frontend)
