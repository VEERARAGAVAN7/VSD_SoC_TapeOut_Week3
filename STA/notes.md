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

---

## ⚙️ **Understanding Timing Paths**

Every timing path connects two sequential elements (or I/O ports). A typical **timing path** includes:

Clock Source → Clock Network → Launch Flip-Flop → Combinational Logic → Capture Flip-Flop



**Major timing paths:**
1. **Input to Register Path** – from an input port to a flip-flop.  
2. **Register to Register Path** – between two flip-flops (most common).  
3. **Register to Output Path** – from a flip-flop to an output port.  
4. **Input to Output Path** – purely combinational paths.  

Each of these paths has **delay** that must satisfy timing constraints.

---

## 🕒 **Arrival Time & Required Time**

### 🟦 **Arrival Time (AT):**
The **actual time** at which a signal arrives at the destination (e.g., D-pin of a flip-flop).  
It includes delays from:
- Source clock edge
- Propagation delay through launch flop
- Delay through combinational logic and interconnect

\[
\text{Arrival Time} = \text{Clock Edge Time} + \text{Clock-to-Q Delay} + \text{Combinational Delay}
\]

### 🟨 **Required Time (RT):**
The **latest time** by which the signal must arrive to meet setup or hold constraints.  
It depends on:
- Clock period
- Setup or hold time of the capturing flip-flop
- Clock skew and jitter

\[
\text{Required Time (Setup)} = \text{Clock Period} - \text{Setup Time}
\]

\[
\text{Required Time (Hold)} = \text{Hold Time}
\]

---

## ⚖️ **Setup and Hold Analysis**

Timing analysis focuses on ensuring that **setup and hold constraints** are satisfied for every path.

### 🧩 **Setup Analysis:**
Setup analysis ensures that data **arrives before the active clock edge** at the capturing flip-flop.

\[
\text{Setup Slack} = \text{Required Time} - \text{Arrival Time}
\]

- If **Slack ≥ 0** → Setup check passes ✅  
- If **Slack < 0** → Setup violation ❌ (data arrives late)

**Setup checks** are performed at **slow corner (max delay)** because longer delays increase the chance of violations.

### ⚡ **Hold Analysis:**
Hold analysis ensures that data **does not change too soon** after the clock edge, maintaining stability.

\[
\text{Hold Slack} = \text{Arrival Time} - \text{Required Time}
\]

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

