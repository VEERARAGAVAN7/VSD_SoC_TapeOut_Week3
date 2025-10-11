# ⏱️ Week 3 — Static Timing Analysis (STA)

<div align="center">

![RISC-V](https://img.shields.io/badge/RISC--V-SoC%20Tapeout-blue?style=for-the-badge&logo=riscv)
![VSD](https://img.shields.io/badge/VSD-Program-orange?style=for-the-badge)
![India](https://img.shields.io/badge/Made%20in-India-saffron?style=for-the-badge)

</div>

---

## 🧭 **Introduction**

**Static Timing Analysis (STA)** is a **cornerstone step in the VLSI design flow** — performed after synthesis and before layout (and repeated after layout).  
It verifies that the **design meets timing constraints** without running functional simulations.

STA ensures that signals travel through the circuit within the required time limits to guarantee **reliable operation at the target clock frequency**.

#### STA can be done in various stages of RTL to GDS flow

![STA_FLOW](Screenshots/flow.png)
---

## ⚙️ **Understanding Timing Paths**

Every timing path connects two sequential elements (or I/O ports). A typical **timing path** includes:

Clock Source → Clock Network → Launch Flip-Flop → Combinational Logic → Capture Flip-Flop



**Major timing paths:**
1. **Input to Register Path** – from an input port to a flip-flop.  
2. **Register to Register Path** – between two flip-flops (most common).  
3. **Register to Output Path** – from a flip-flop to an output port.  
4. **Input to Output Path** – purely combinational paths.  

![Timing paths](Screenshots/tp.png)

Each of these paths has **delay** that must satisfy timing constraints.

---

## 🕒 **Arrival Time & Required Time**

### 🟦 **Arrival Time (AT):**
The **actual time** at which a signal arrives at the destination (e.g., D-pin of a flip-flop).  
It includes delays from:
- Source clock edge
- Propagation delay through launch flop
- Delay through combinational logic and interconnect


### 🟨 **Required Time (RT):**
The **latest time** by which the signal must arrive to meet setup or hold constraints.  
It depends on:
- Clock period
- Setup or hold time of the capturing flip-flop
- Clock skew and jitter


---

## ⚖️ **Setup and Hold Analysis**

Timing analysis focuses on ensuring that **setup and hold constraints** are satisfied for every path.

### 🧩 **Setup Analysis:**
Setup analysis ensures that data **arrives before the active clock edge** at the capturing flip-flop.

{Setup Slack} = {Required Time} - {Arrival Time}


- If **Slack ≥ 0** → Setup check passes ✅  
- If **Slack < 0** → Setup violation ❌ (data arrives late)

**Setup checks** are performed at **slow corner (max delay)** because longer delays increase the chance of violations.

### ⚡ **Hold Analysis:**
Hold analysis ensures that data **does not change too soon** after the clock edge, maintaining stability.

{Hold Slack} = {Arrival Time} - {Required Time}


- If **Slack ≥ 0** → Hold check passes ✅  
- If **Slack < 0** → Hold violation ❌ (data changes too early)

**Hold checks** are performed at **fast corner (min delay)** because faster paths may violate the hold constraint.

---

## 🧮 **Types of Timing Checks**

| Type | Description | Example |
|------|--------------|----------|
| **Setup Check** | Ensures data arrives early enough before the next clock edge | Violated if path is too slow |
| **Hold Check** | Ensures data remains stable after the clock edge | Violated if path is too fast |
| **Recovery Check** | Ensures asynchronous control (like reset) deassertion occurs in time before active clock edge | Async reset release |
| **Removal Check** | Ensures async signal is not removed too early after clock edge | Async reset hold time |
| **Pulse Width Check** | Ensures clock or control pulses meet min high/low time | Clock duty cycle check |

---

## 📂 **Files Used in Static Timing Analysis**

| File Type | Extension | Description |
|------------|------------|--------------|
| **Gate-Level Netlist** | `.v` | Output of synthesis (contains cell instances and interconnections) |
| **Standard Cell Library** | `.lib` | Provides timing and power info for each standard cell at specific PVT corner |
| **Constraints File** | `.sdc` | Defines clocks, input/output delays, exceptions, and design constraints |
| **Parasitic File (optional)** | `.spef` / `.sdf` | Captures interconnect delays and capacitances after layout |
| **Timing Report** | `.rpt` | Generated output showing slack, delay, and violations |

---

## 🧠 **STA Flow Summary**

1. Read Libraries
2. Read Netlist
3. Read Contraints
4. Update Timing
5. Report Timing

### Timing Analysis Using Inline Commands

```
tcl

# Instructs OpenSTA to read and load the Liberty file "nangate45_slow.lib.gz".
read_liberty /home/veeraragavan/VSD_Soc_TapeOut_Program/week3/VSDBabySoC/OpenSTA/examples/nangate45_slow.lib.gz

# Intructs OpenSTA to read and load the Verilog file (gate level verilog netlist) "example1.v"
read_verilog /home/veeraragavan/VSD_Soc_TapeOut_Program/week3/VSDBabySoC/OpenSTA/examples/example1.v

# Using "top," which stands for the main module, links the Verilog code with the Liberty timing cells.
link_design top

# Create a 10ns clock named 'clk' for clk1, clk2, and clk3 inputs 
create_clock -name clk -period 10 {clk1 clk2 clk3}

# Set 0ns input delay for inputs in1 and in2 relative to clock 'clk'
set_input_delay -clock clk 0 {in1 in2}

# Report of the timing checks for the design 
report_checks

```

![STA_Setup](Screenshots/sta_bsyn.png)


## 🧮 Static Timing Analysis Report – OpenSTA

The image shows a Static Timing Analysis (STA) session performed using OpenSTA, an open-source timing analysis tool. The commands executed define the design environment, apply timing constraints, and generate a detailed timing report.

### ⚙️ Commands Used

1. read_liberty – Loads the standard cell library (nangate45_slow.lib.gz) which provides cell delay and timing characteristics.
2. read_verilog – Imports the synthesized Verilog design (example1.v).
3. link_design – Connects the top-level module and resolves references.
4. create_clock – Defines a clock (clk) with a 10 ns period.
5. set_input_delay – Specifies input arrival time relative to the clock.
6. report_checks – Generates setup/hold timing analysis reports.

### 🧩 Report Explanation

- Startpoint → Launch flip-flop (r2) triggered by the clock’s rising edge.
- Endpoint → Capture flip-flop (r3) triggered by the same clock edge.
- Path Type: max → Indicates a setup analysis (checking data arrives before the next clock edge).

### 📊 Key Parameters
#### Term               ---    	Meaning
- Data Arrival Time	- Total time for data to propagate from the startpoint to endpoint.
- Data Required Time	- The latest permissible time data can arrive to meet setup requirements.
- Library Setup Time	- Time margin required by the capturing flip-flop before the clock edge.
- Slack	The difference between required and arrival times.
- 🟢 Slack (MET) = Timing is satisfied.

### ✅ Observation

- The setup slack is +9.43 ns, indicating that the path easily meets the timing constraint (no setup violation).
- The analysis confirms proper timing closure under the specified clock period and library corner.

### 📘 Purpose of the Screenshot

#### This figure demonstrates:

- How STA validates timing correctness post-synthesis.
- The typical command sequence for OpenSTA timing analysis.
- A successful timing path with positive slack (MET), verifying design stability.

### Synthesizing the design

Verilog Netlist: example1.v

```
code

module top (in1, in2, clk1, clk2, clk3, out);
  input in1, in2, clk1, clk2, clk3;
  output out;
  wire r1q, r2q, u1z, u2z;

  DFF_X1 r1 (.D(in1), .CK(clk1), .Q(r1q));
  DFF_X1 r2 (.D(in2), .CK(clk2), .Q(r2q));
  BUF_X1 u1 (.A(r2q), .Z(u1z));
  AND2_X1 u2 (.A1(r1q), .A2(u1z), .ZN(u2z));
  DFF_X1 r3 (.D(u2z), .CK(clk3), .Q(out));
endmodule 


```

Here are the commands for Yosys synthesis for example1.v:


```
bash

cd ~/VLSI/VSDBabySoC/OpenSTA/examples/
yosys
read_liberty -lib nangate45_slow.lib
read_verilog example1.v
synth -top top
show


4. Printing statistics.

=== top ===

        +----------Local Count, excluding submodules.
        | 
       10 wires
       10 wire bits
       10 public wires
       10 public wire bits
        6 ports
        6 port bits
        5 cells
        1   AND2_X1
        1   BUF_X1
        3   DFF_X1


yosys> show


```
Below is the netlist diagram generated using Yosys.

![Net](Screenshots/net_pic.png)

#### SPEF-Based Timing Analysis

Here’s the same OpenSTA timing analysis flow with added SPEF-based parasitic modeling:

This enables more realistic delay and slack computation by including post-layout RC data, improving timing signoff precision.

```
sta
```
```
read_liberty /home/veeraragavan/VSD_Soc_TapeOut_Program/week3/VSDBabySoC/OpenSTA/examples/nangate45_slow.lib.gz
read_verilog /home/veeraragavan/VSD_Soc_TapeOut_Program/week3/VSDBabySoC/OpenSTA/examples/example1.v
link_design top
read_spef /home/veeraragavan/VSD_Soc_TapeOut_Program/week3/VSDBabySoC/OpenSTA/examples/example1.dspef
create_clock -name clk -period 10 {clk1 clk2 clk3}
set_input_delay -clock clk 0 {in1 in2}
report_checks
```
![SPEF_Timing_Analysis](Screenshots/spef_sta.png)
