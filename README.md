# 🚦 Traffic Light Controller

ASIC Design Flow (RTL-to-GDSII)


## 📖 Overview
This project demonstrates a full RTL-to-GDSII implementation pipeline for a 6-state Traffic Light Controller. The design was authored in Verilog and taken through logic synthesis and physical design using industry-standard Cadence EDA tools.

## 🛠️ Design Specifications
Hardware Description Language: Verilog

Logic Synthesis: Cadence Genus

Physical Design (P&R): Cadence Innovus

Architecture: 6-state Finite State Machine (FSM) controlling Main and Secondary roads based on specific timing parameters.

## 📊 Logic Synthesis (Cadence Genus)
The Verilog RTL was synthesized using Cadence Genus to map behavioral logic into technology-specific standard cells.

<img width="615" height="394" alt="image" src="https://github.com/user-attachments/assets/d87e4025-db66-4de8-8b83-018e40573de7" />

## ⚡ Physical Design (Cadence Innovus)
Following synthesis, the netlist was imported into Cadence Innovus for the physical design flow. This encompassed floorplanning, placement, Clock Tree Synthesis (CTS), routing, and timing closure.

Clock Tree Synthesis (CTS): Successfully implemented to minimize clock skew and optimize insertion delay.

Routing: Completed standard cell and net routing with verified timing analysis.

## Clock Tree Synthesis & Routed Layout
Successfully implemented to minimize skew and insertion delay.

Routing: Completed standard cell and net routing with verified timing analysis.
