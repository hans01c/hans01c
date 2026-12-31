<div align="center">

# Hi, I'm Hans (Kuan-Yu Chang) 👋

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=22&pause=1200&color=1F6FEB&center=true&vCenter=true&width=600&lines=Digital+IC+Design+%26+Verification;Embedded+Firmware;FPGA+%2F+SoC+Integration" alt="Digital IC Design & Verification | Embedded Firmware | FPGA / SoC Integration" />

🎓 **MEng, Electrical & Computer Engineering @ University of Toronto**

I work where digital hardware meets the firmware that runs it:<br/>
RTL design, mixed-signal verification, and bare-metal software on SoCs.

<a href="https://linkedin.com/in/kuan-yu-chang-430aa3232"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
<a href="mailto:grouper.chang@outlook.com"><img src="https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=maildotru&logoColor=white" alt="Email" /></a>

</div>

---

## 🧭 What I do

```mermaid
flowchart LR
    A["🧠 RTL Design<br/>Verilog · SystemVerilog"]:::rtl --> B["🔬 Verification<br/>Questa · Cadence AMS"]:::verif
    B --> C["📐 Layout & Integration<br/>Virtuoso · DRC/LVS · PEX"]:::layout
    A --> D["🔌 FPGA / SoC<br/>Vivado · Zynq UltraScale+"]:::soc
    D --> E["⚙️ Bare-metal Firmware<br/>C on Cortex-A53"]:::fw

    classDef rtl fill:#1f6feb,stroke:#0b3d91,color:#fff
    classDef verif fill:#8957e5,stroke:#4c2889,color:#fff
    classDef layout fill:#d29922,stroke:#7d5a10,color:#fff
    classDef soc fill:#2da44e,stroke:#116329,color:#fff
    classDef fw fill:#cf222e,stroke:#82071e,color:#fff
```

## 🚀 What I'm working on

| | Project | What I'm doing |
|:-:|---|---|
| 📡 | **Time-Interleaved ADC Calibration** | Bare-metal C firmware on a Zynq UltraScale+ that calibrates gain, offset and timing skew between the sub-ADCs of a high-speed ADC |
| ⚡ | **[PulseGEMM](https://github.com/hans01c/PulseGEMM)** | INT8 systolic-array matrix-multiply accelerator in SystemVerilog for the DE1-SoC. A 4×4 array runs 8×8×8 GEMMs on the board, driven from ARM Linux over Avalon-MM; now adding a quantized linear layer with ReLU |

## 📌 Featured projects

| | Project | What I did |
|:-:|---|---|
| 🧮 | **[IRIS: Secure SRAM Compute-in-Memory Chip](https://github.com/hans01c/IRIS)**<br/><sub>65 nm · Verilog · Cadence AMS · team of 5</sub> | Designed the 16×16 dual-port 8T output memory, the memory-periphery controller RTL and custom periphery circuits (with a teammate), the transistor-level AMS testbench for the whole memory, and the pad-frame plan. The team's full-chip layout is LVS-correct and meets timing at 200 MHz (not fabricated) |
| 🧠 | **[5-Stage Pipelined MIPS Processor](https://github.com/hans01c/MIPS_Processor)**<br/><sub>SystemVerilog · Icarus Verilog</sub> | 32-bit core with forwarding, a 64-entry BTB, return-address stack, data cache and precise exceptions. Branch prediction cut CPI from 1.50 to 1.17 on the benchmark loop (simulation) |
| 🖼️ | **[FPGA Image Convolution](https://github.com/hans01c/FPGA-Image-Convolution)**<br/><sub>SystemVerilog · Arria 10 · AVX/OpenMP · CUDA</sub> | Pipelined 3×3 convolution engine producing 1 pixel per cycle, with a 442 MHz Fmax, compared against CPU and GPU implementations on speed, power and area |
| 🗺️ | **[FPGA RAM Mapper](https://github.com/hans01c/FPGA-RAM-Mapper)**<br/><sub>C++ · CAD</sub> | CAD tool that maps logical RAMs onto LUTRAM and block RAM, greedily minimizing estimated chip area; maps 69 benchmark circuits in under a second |
| 🔁 | **[UART Transmitter](https://github.com/hans01c/UART_Transmitter)**<br/><sub>VHDL · DE2-115</sub> | UART transmitter with memory-mapped registers and a selectable baud rate (300 to 38,400 bps), sending live traffic-light controller states as ASCII debug messages |

## 🛠️ Previously

| | Role | What I did |
|:-:|---|---|
| 🤖 | **ITRI: Robotics System Performance** | Profiled ROS 2 and NVIDIA Jetson pipelines for robotic systems; built real-time control experiments |

## 🧰 Tech stack

**Languages**<br/>
![SystemVerilog](https://img.shields.io/badge/SystemVerilog-1f6feb?style=flat-square)
![Verilog](https://img.shields.io/badge/Verilog-0b3d91?style=flat-square)
![VHDL](https://img.shields.io/badge/VHDL-5a32a3?style=flat-square)
![C](https://img.shields.io/badge/C-A8B9CC?style=flat-square&logo=c&logoColor=black)
![C++](https://img.shields.io/badge/C%2B%2B-00599C?style=flat-square&logo=cplusplus&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![CUDA](https://img.shields.io/badge/CUDA-76B900?style=flat-square&logo=nvidia&logoColor=white)
![Tcl](https://img.shields.io/badge/Tcl-e4cc98?style=flat-square)
![Shell](https://img.shields.io/badge/Shell-4EAA25?style=flat-square&logo=gnubash&logoColor=white)

**EDA**<br/>
![Cadence Virtuoso](https://img.shields.io/badge/Cadence_Virtuoso-c8102e?style=flat-square)
![Spectre / AMS](https://img.shields.io/badge/Spectre_%2F_AMS-8957e5?style=flat-square)
![Questa](https://img.shields.io/badge/Questa-00a3e0?style=flat-square)
![Verilator](https://img.shields.io/badge/Verilator-2da44e?style=flat-square)

**FPGA & SoC**<br/>
![AMD Vivado / Vitis](https://img.shields.io/badge/AMD_Vivado_%2F_Vitis-ED1C24?style=flat-square&logo=amd&logoColor=white)
![Quartus](https://img.shields.io/badge/Quartus-0071C5?style=flat-square&logo=intel&logoColor=white)
![Zynq UltraScale+](https://img.shields.io/badge/Zynq_UltraScale%2B-d29922?style=flat-square)
![AXI](https://img.shields.io/badge/AXI-6e7781?style=flat-square)
![Avalon-MM](https://img.shields.io/badge/Avalon--MM-0071C5?style=flat-square)
![JESD204B](https://img.shields.io/badge/JESD204B-bf3989?style=flat-square)

**Embedded**<br/>
![Bare-metal C](https://img.shields.io/badge/Bare--metal_C-555555?style=flat-square)
![Embedded Linux](https://img.shields.io/badge/Embedded_Linux-FCC624?style=flat-square&logo=linux&logoColor=black)
![ROS 2](https://img.shields.io/badge/ROS_2-22314E?style=flat-square&logo=ros&logoColor=white)
![UART / SPI](https://img.shields.io/badge/UART_%2F_SPI-0e8a16?style=flat-square)
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)

---

<div align="center">
<sub>Open to roles in digital IC design & verification, FPGA/ASIC development, and embedded firmware.</sub>
</div>
