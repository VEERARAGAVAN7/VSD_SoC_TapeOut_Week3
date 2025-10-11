# 🖥️ Post-Synthesis GLS & STA Fundamentals — Week 3

<div align="center">

![RISC-V](https://img.shields.io/badge/RISC--V-SoC%20Tapeout-blue?style=for-the-badge&logo=riscv)
![VSD](https://img.shields.io/badge/VSD-Program-orange?style=for-the-badge)
![India](https://img.shields.io/badge/Made%20in-India-saffron?style=for-the-badge)

</div>

<div align="center">

📝 RTL Design → 🔄 Synthesis → 🧪 GLS & STA → 🏗️ Physical Design → 🎯 Tapeout Ready

</div>

---

## 📅 Week 3 — Post-Synthesis Simulation GLS & STA

This week’s focus was on **Post-Synthesis Gate-Level Simulation (GLS)** and understanding the **Static Timing Analysis (STA) fundamentals** for the VSDBabySoC.

After verifying the RTL-level functionality and completing synthesis, we ensure that the synthesized netlist behaves functionally identical to the RTL and meets all **timing constraints** using **OpenSTA**.

---


### 🧪 Synthesis

### 📌 Objective

- Convert the RTL design into a **gate-level netlist** mapped to **Sky130 standard cells**.  
- Optimize the design for **timing, area, and power**.

### 🧰 Steps Performed

1. Load RTL design and libraries into Yosys  
2. Perform synthesis (`synth -top vsdbabysoc`)  
3. Map design using `dfflibmap`, `abc`, and `techmap`  
4. Generate synthesized netlist and reports  

```bash
yosys> read_liberty -lib sky130_fd_sc_hd__tt_025C_1v80.lib
yosys> read_verilog vsdbabysoc.v
yosys> synth -top vsdbabysoc
yosys> dfflibmap -liberty sky130_fd_sc_hd__tt_025C_1v80.lib
yosys> abc -liberty sky130_fd_sc_hd__tt_025C_1v80.lib
yosys> write_verilog vsdbabysoc_synth.v
```
![Synthesizing](Screenshots/synth.png)


### 🧪 Post-Synthesis Simulation (GLS)

### 📌 Objective
- Verify the **functional equivalence** between the RTL and synthesized netlist.  
- Identify **mismatches**, uninitialized (‘X’) signals, or **timing violations**.

---

### 🧰 Steps Performed
1. Compile testbench + synthesized netlist + standard cell library models  
2. Run simulation using `iverilog`  
3. Observe output and verify waveform correctness in `gtkwave`

```bash
iverilog -o post_synth_sim.out testbench.v vsdbabysoc_synth.v \
    /path/to/sky130_fd_sc_hd.v
vvp post_synth_sim.out
gtkwave post_synth_sim.vcd
```

![Post_synth_sim](Screenshots/post_synth_wf.png)

### 🧪 Static Timing Analysis(STA)

### 📌 Objective

To ensure that the design meets timing requirements — i.e., all signals propagate within defined setup and hold constraints across all timing paths.



### ⚡ What is STA?

Static Timing Analysis (STA) is a method of verifying the timing performance of a circuit without applying input vectors.
It analyzes all possible paths for timing violations based on clock, setup, and hold requirements.

STA ensures:
- No Setup Violation (data arrives too late before the clock edge)
- No Hold Violation (data changes too soon after the clock edge)

![STA](Screenshots/spef_sta.png)


## 🌟 Key Learnings from Week 3
- Gained hands-on with Yosys synthesis flow using multiple .lib files.
- Verified equivalence between RTL simulation and Gate-Level Simulation (GLS).
- Fundamental of STA (Timing paths,setup and hold analysis).
- Experienced challenges like missing include files, library mismatches, and fixed them.

## 🙏 **Acknowledgment**

<div align="center">

### 🏆 **Program Leadership & Support**

I am thankful to [**Kunal Ghosh**](https://github.com/kunalg123) and Team **[VLSI System Design (VSD)](https://vsdiat.vlsisystemdesign.com/)** for their continuous guidance and mentorship throughout **Week 3 — Pre-Synthesis, Synthesis, and Post-Synthesis Flow** of the **RISC-V SoC Tapeout Program**.

</div>

---

## 📈 **Weekly Progress Tracker**

![Week 1](https://img.shields.io/badge/Week%201-RTL%20Foundations-success?style=flat-square)
![Week 2](https://img.shields.io/badge/Week%202-SoC_Design%20Flow-success?style=flat-square)
![Week 3](https://img.shields.io/badge/Week%203-STA-lightgrey?style=flat-square)
![Week 4](https://img.shields.io/badge/Week%204-upcoming-lightgrey?style=flat-square)

### 🚀 **Journey Continues...**

In the upcoming weeks, I will dive into **Synthesis and Post-Synthesis Simulation(GLS), STA **,Timing closure and finally prepare the SoC for **tapeout readiness** 🚀

---

**🔗 Program Links:**

[![VSD Website](https://img.shields.io/badge/VSD-Official%20Website-blue?style=flat-square)](https://vsdiat.vlsisystemdesign.com/)  
[![RISC-V](https://img.shields.io/badge/RISC--V-International-green?style=flat-square)](https://riscv.org/)  
[![Efabless](https://img.shields.io/badge/Efabless-Platform-orange?style=flat-square)](https://efabless.com/)

**👨‍💻 Participant:** [VEERARAGAVAN7](https://github.com/VEERARAGAVAN7)

