






## ⚙️ Synthesis (Yosys)

### 📌 Objective

- Convert the RTL design into a gate-level netlist mapped to SKY130 standard cells.
- Optimize the design for timing, area, and power.

![Synthesizing](Screenshots/synth.png)


## 🧪 Post-Synthesis Simulation (GLS)
### 📌 Objective

- Validate that the synthesized netlist works the same as the RTL.
- Catch mismatches, uninitialized signals (X), or timing issues.

1. Compile testbench + netlist + standard cell models
2. Run simulation
3. View waveforms in GTKWave

![Post_synth_sim](Screenshots/post_synth_wf.png)



## 🌟 Key Learnings from Week 2
- Gained hands-on with Yosys synthesis flow using multiple .lib files.
- Verified equivalence between RTL simulation and Gate-Level Simulation (GLS).
- Experienced challenges like missing include files, library mismatches, and fixed them.
