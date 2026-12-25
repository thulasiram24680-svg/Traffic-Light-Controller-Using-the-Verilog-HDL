Traffic-Light-Controller-Using-the-Verilog-HDL
 
PROJECT OVERVIEW : 
This project implements a simple Traffic Light Controller using Verilog HDL based on a Finite State Machine (FSM). It controls three traffic light signals: RED, GREEN, and YELLOW, following a predefined sequence.

FEATURES :
Three-state FSM design (RED, GREEN, YELLOW).

Clock-synchronized state transitions.

Active-high asynchronous reset.

Separate next-state and output logic.

Testbench-based functional verification.

Waveform analysis using EPWave.

STATE TRANSITIONS

Current State ---->        Next State

RED ---->                   GREEN

GREEN    ---->              YELLOW

YELLOW        ---->          RED


TOOLS USED : 
Verilog HDL, 
EDA Playground,
Icarus Verilog

PROJECT FILE : 
design.sv – RTL design of the traffic light controller.

testbench.sv – Testbench for verifying state transitions and reset behaviour.

SIMULATION AND VERIFICATION : 
The design was simulated using Icarus Verilog on EDA Playground. The testbench verifies:

Initial reset operation.

RED to GREEN transition.

GREEN to YELLOW transition.

YELLOW to RED transition.

Asynchronous reset during operation.

EPWave was used to observe clock, reset, FSM states, and traffic light output signals.

LEARNING OUTCOMES
Through this project, I gained practical experience in FSM design, Verilog coding, asynchronous reset implementation, testbench development, simulation, and waveform analysis.

This project helped me strengthen my understanding of RTL design and functional verification. 
