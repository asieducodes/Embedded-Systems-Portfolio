<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0D1117,50:00D4FF,100:1D9E75&height=200&section=header&text=Embedded%20Systems%20Portfolio&fontSize=32&fontColor=ffffff&fontAlignY=38&desc=Asiedu%20Seth%20Osei%20%C2%B7%20KNUST%20Computer%20Engineering&descAlignY=58&descSize=16" alt="header"/>

[![STM32](https://img.shields.io/badge/STM32-Register--Level-03234B?style=for-the-badge&logo=stmicroelectronics&logoColor=white)](https://github.com/asieducodes/Embedded-Systems-Portfolio)
[![Embedded C](https://img.shields.io/badge/Embedded_C-No_HAL-00599C?style=for-the-badge&logo=c&logoColor=white)](https://github.com/asieducodes/Embedded-Systems-Portfolio)
[![Verilog](https://img.shields.io/badge/Verilog-RTL_Design-FF6F00?style=for-the-badge&logo=xilinx&logoColor=white)](https://github.com/asieducodes/Embedded-Systems-Portfolio)
[![VHDL](https://img.shields.io/badge/VHDL-FPGA-6929C4?style=for-the-badge)](https://github.com/asieducodes/Embedded-Systems-Portfolio)

[![KiCad](https://img.shields.io/badge/KiCad-Schematics-314CB0?style=flat-square&logo=kicad&logoColor=white)](https://www.kicad.org)
[![Proteus](https://img.shields.io/badge/Proteus-Simulation-FF8C00?style=flat-square)](https://www.labcenter.com)
[![ModelSim](https://img.shields.io/badge/ModelSim-FPGA_Sim-6929C4?style=flat-square)](https://www.intel.com/modelsim)
[![Workflow](https://img.shields.io/badge/10--Phase-Engineering_Workflow-1D9E75?style=flat-square)](https://github.com/asieducodes/Embedded-Systems-Portfolio)
[![Projects](https://img.shields.io/badge/Projects-14_Planned-30363D?style=flat-square)](https://github.com/asieducodes/Embedded-Systems-Portfolio)
[![KNUST](https://img.shields.io/badge/KNUST-Year_3_CompEng-0057A8?style=flat-square)](https://www.knust.edu.gh)
[![GitHub](https://img.shields.io/badge/@asieducodes-Follow-181717?style=flat-square&logo=github)](https://github.com/asieducodes)

</div>

---

## 👤 Engineer Profile

<div align="center">

| | |
|:---|:---|
| **Name** | Seth Anum Asiedu |
| **Program** | BSc Computer Engineering — KNUST, Year 3 |
| **GitHub** | [@asieducodes](https://github.com/asieducodes) |
| **Domains** | Embedded Systems · Digital System Design · Backend · Data Engineering |
| **Target Roles** | Embedded Systems Engineer · Firmware Engineer · FPGA / RTL Engineer |
| **Languages** | `C (register-level)` · `Verilog` · `VHDL` · `Python` · `SQL` |
| **Tools** | STM32CubeIDE · Proteus · Wokwi · ModelSim · KiCad · PlatformIO |
| **Reference** | RM0008 (STM32F1) · ARM Cortex-M3 TRM · IEEE 1364-2001 |

</div>

---

## 📁 Repository Structure

```
Embedded-Systems-Portfolio/
│
├── STM32-Projects/
│   ├── 01-LED-Driver-Register-Level/     ← 🔨 In Progress
│   ├── 02-UART-Driver/
│   ├── 03-SPI-Driver/
│   ├── 04-I2C-Driver/
│   ├── 05-Digital-Thermometer/
│   ├── 06-Smart-Home-Controller/
│   └── 07-RTOS-Task-Scheduler/
│
├── AVR-Projects/
├── ESP32-Projects/
├── RTOS-Projects/
├── Drivers/                              ← Reusable portable driver modules
│
├── FPGA-Projects/
│   ├── Verilog/
│   │   ├── 01-ALU/
│   │   ├── 02-Traffic-Light-Controller/
│   │   ├── 03-UART-Transmitter/
│   │   ├── 04-UART-Receiver/
│   │   ├── 05-Vending-Machine-FSM/
│   │   ├── 06-4bit-CPU/
│   │   └── 07-RISCV-Mini-Core/
│   ├── VHDL/
│   ├── Testbenches/
│   └── Waveforms/
│
├── Schematics/
├── PCB-Designs/
├── Simulations/
├── Documentation/
└── Engineering-Reports/
```

Every project folder follows this internal structure:

```
XX-Project-Name/
├── src/                     # Source files (.c / .v / .vhd)
├── inc/                     # Header files
├── Schematics/              # KiCad files + exported PDF
├── Simulations/             # Proteus / Wokwi / ModelSim files
├── Tests/                   # Test plan, cases, results tables
├── Documentation/
│   ├── README.md
│   ├── Debug-Logbook.md
│   └── Engineering-Report.md
└── Waveforms/               # GTKWave / ModelSim captures (FPGA)
```

---

## ⚙️ 10-Phase Engineering Workflow

> Every project in this portfolio goes through the same workflow used in professional embedded engineering teams. No project reaches implementation without a verified design, and no project ships without a test plan and debug logbook.

<div align="center">

| Phase | Name | Key Deliverable |
|:---:|:---|:---|
| `01` | **Project Planning** | Problem statement · objectives · functional & non-functional requirements · constraints |
| `02` | **System Design** | Block diagrams · pin mapping · state machines · signal flow |
| `03` | **Schematic Design** | KiCad schematic · component selection · datasheet analysis · review checklist |
| `04` | **Simulation** | Proteus / Wokwi / ModelSim — verified before touching hardware |
| `05` | **Implementation** | Register-level C / RTL Verilog — no HAL, no abstraction shortcuts |
| `06` | **Testing & Validation** | Test plan · expected vs actual outputs · pass/fail criteria · edge cases |
| `07` | **Debugging Logbook** | Problem · root cause · fix applied · lesson learned |
| `08` | **GitHub Documentation** | Professional README for every project |
| `09` | **Engineering Report** | Abstract → Introduction → Methodology → Results → Conclusion |
| `10` | **Portfolio Review** | Recruiter-perspective score across 7 engineering dimensions |

</div>

---

## 🔧 Embedded C Track — STM32F103C8T6

<div align="center">

[![STM32CubeIDE](https://img.shields.io/badge/IDE-STM32CubeIDE-03234B?style=flat-square&logo=stmicroelectronics&logoColor=white)](https://www.st.com/en/development-tools/stm32cubeide.html)
[![GCC](https://img.shields.io/badge/Compiler-arm--none--eabi--gcc-00599C?style=flat-square&logo=gnu&logoColor=white)](https://developer.arm.com/Tools%20and%20Software/GNU%20Toolchain)
[![No HAL](https://img.shields.io/badge/Abstraction-No_HAL_%2F_No_LL-FF4444?style=flat-square)](https://github.com/asieducodes/Embedded-Systems-Portfolio)
[![Reference](https://img.shields.io/badge/Reference-RM0008-555555?style=flat-square)](https://www.st.com/resource/en/reference_manual/rm0008.pdf)

</div>

All Embedded C projects target the **STM32F103C8T6 (Blue Pill)** using direct peripheral register access via **RM0008**. No STM32 HAL or LL drivers appear in any source file. Each project builds on the register-level understanding established by the previous one.

<div align="center">

| # | Project | Core Registers | Key Concepts | Status |
|:---:|:---|:---|:---|:---:|
| 01 | [LED Driver (Register-Level)](STM32-Projects/01-LED-Driver-Register-Level/README.md) | `RCC_APB2ENR` · `GPIOB_CRL` · `GPIOB_ODR` | Clock enable · GPIO config · bit manipulation · binary counter · chase pattern | 🔨 |
| 02 | [UART Driver](STM32-Projects/02-UART-Driver/README.md) | `USART_BRR` · `USART_CR1` · `USART_DR` | Baud rate calc · TX/RX polling · framing | 🔜 |
| 03 | [SPI Driver](STM32-Projects/03-SPI-Driver/README.md) | `SPI_CR1` · `SPI_CR2` · `SPI_DR` | Master mode · CPOL/CPHA · NSS control | 🔜 |
| 04 | [I2C Driver](STM32-Projects/04-I2C-Driver/README.md) | `I2C_CCR` · `I2C_CR1` · `I2C_SR1` | Start/stop · ACK/NACK · clock stretching | 🔜 |
| 05 | [Digital Thermometer](STM32-Projects/05-Digital-Thermometer/README.md) | `ADC_CR2` · `ADC_SQR` · `ADC_DR` | ADC config · LM35/DS18B20 · LCD output | 🔜 |
| 06 | [Smart Home Controller](STM32-Projects/06-Smart-Home-Controller/README.md) | Multi-peripheral | GPIO + UART + I2C system integration | 🔜 |
| 07 | [RTOS Task Scheduler](STM32-Projects/07-RTOS-Task-Scheduler/README.md) | FreeRTOS API | Task creation · semaphores · queues · priorities | 🔜 |

</div>

---

## 🔌 FPGA / Digital Design Track — Verilog & VHDL

<div align="center">

[![Verilog](https://img.shields.io/badge/HDL-Verilog_IEEE_1364--2001-FF6F00?style=flat-square)](https://github.com/asieducodes/Embedded-Systems-Portfolio)
[![VHDL](https://img.shields.io/badge/HDL-VHDL-6929C4?style=flat-square)](https://github.com/asieducodes/Embedded-Systems-Portfolio)
[![ModelSim](https://img.shields.io/badge/Simulation-ModelSim-4A90D9?style=flat-square)](https://www.intel.com/modelsim)
[![GTKWave](https://img.shields.io/badge/Waveforms-GTKWave-2ea44f?style=flat-square)](http://gtkwave.sourceforge.net)
[![Vivado](https://img.shields.io/badge/Synthesis-Vivado-FF0000?style=flat-square&logo=xilinx&logoColor=white)](https://www.xilinx.com/products/design-tools/vivado.html)

</div>

All FPGA projects are written in **Verilog (IEEE 1364-2001)** or **VHDL**, simulated with **ModelSim**, and waveforms captured in **GTKWave**. Each project includes a testbench and waveform capture before synthesis.

<div align="center">

| # | Project | Design Type | Key Concepts | Status |
|:---:|:---|:---:|:---|:---:|
| 01 | [ALU](FPGA-Projects/Verilog/01-ALU/README.md) | Combinational | Arithmetic/logic ops · carry · zero · overflow flags | 🔜 |
| 02 | [Traffic Light Controller](FPGA-Projects/Verilog/02-Traffic-Light-Controller/README.md) | Moore FSM | State encoding · timing · output logic | 🔜 |
| 03 | [UART Transmitter](FPGA-Projects/Verilog/03-UART-Transmitter/README.md) | Sequential | Shift register · baud clock divider · start/stop bits | 🔜 |
| 04 | [UART Receiver](FPGA-Projects/Verilog/04-UART-Receiver/README.md) | Sequential | Start bit detection · oversampling · framing errors | 🔜 |
| 05 | [Vending Machine FSM](FPGA-Projects/Verilog/05-Vending-Machine-FSM/README.md) | Mealy FSM | Datapath + control separation · coin logic | 🔜 |
| 06 | [4-bit CPU](FPGA-Projects/Verilog/06-4bit-CPU/README.md) | Datapath | Fetch-decode-execute · register file · simple ISA | 🔜 |
| 07 | [RISC-V Mini Core](FPGA-Projects/Verilog/07-RISCV-Mini-Core/README.md) | Pipeline | Hazard detection · forwarding · pipelined datapath | 🔜 |

</div>

---

## 🛠️ Tools & Environment

<div align="center">

| Category | Tool | Purpose |
|:---|:---|:---|
| **Primary IDE** | STM32CubeIDE | STM32 firmware development |
| **Compiler** | arm-none-eabi-gcc | ARM cross-compilation (bundled with CubeIDE) |
| **Embedded Simulation** | Proteus · Wokwi | Pre-hardware circuit + firmware simulation |
| **FPGA Simulation** | ModelSim | HDL functional + timing simulation |
| **Waveform Viewer** | GTKWave | VCD waveform analysis |
| **FPGA Synthesis** | Vivado · Quartus | RTL to bitstream |
| **Schematic Design** | KiCad | Schematic capture + PCB layout |
| **Debug Hardware** | ST-Link V2 | SWD flashing and live debugging |
| **Version Control** | Git + GitHub | Source control and portfolio hosting |
| **Documentation** | Markdown · LaTeX | READMEs and engineering reports |
| **Reference Docs** | RM0008 · ARM Cortex-M3 TRM | Register-level hardware reference |

</div>

---

## 📋 Documentation Standards

Every project README contains these sections — no exceptions:

```
✅ Problem Statement       — why this project exists
✅ System Architecture     — block diagram and signal flow  
✅ Hardware Requirements   — BOM, component specs, pin mapping table
✅ Functional Requirements — numbered, testable, unambiguous
✅ Build Instructions      — compile → flash → run, step by step
✅ Simulation Results      — screenshots before hardware
✅ Test Results            — pass/fail table with expected vs actual
✅ Debugging Logbook       — every bug, root cause, fix, and lesson
✅ Key Learnings           — what this project teaches the next one
✅ References              — datasheet sections, register names, page numbers
```

> Transparency is intentional. Engineering is not about showing only the working result — it is about demonstrating that you understand **why** it works.

---

## 📊 Portfolio Progress

<div align="center">

| Track | Total | Complete | In Progress | Planned |
|:---|:---:|:---:|:---:|:---:|
| Embedded C (STM32) | 7 | 0 | 1 | 6 |
| FPGA / RTL (Verilog/VHDL) | 7 | 0 | 0 | 7 |
| **Total** | **14** | **0** | **1** | **13** |

</div>

---

## 🏷️ Status Legend

| Badge | Meaning |
|:---:|:---|
| ✅ | Complete — all 10 phases documented and verified |
| 🔨 | In Progress — actively being built |
| 🔜 | Planned — requirements written, not yet implemented |
| 📐 | Design phase only |

---

## 🔗 Connect

<div align="center">

[![GitHub](https://img.shields.io/badge/GitHub-asieducodes-181717?style=for-the-badge&logo=github)](https://github.com/asieducodes)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Seth_Asiedu-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://linkedin.com/in/seth-asiedu)
[![KNUST](https://img.shields.io/badge/University-KNUST_Kumasi-0057A8?style=for-the-badge)](https://www.knust.edu.gh)

</div>

---

<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:1D9E75,50:00D4FF,100:0D1117&height=100&section=footer" alt="footer"/>

*This portfolio is actively maintained. Each project builds on the register-level understanding established by the previous one.*
*Last updated: 2026*

</div>
