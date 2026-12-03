# Traffic Signal State Machine

Hardware-based traffic signal controller that uses **Sequential Logic**, **Combinational Logic**, and **Finite State Machine Design** to control traffic flow between two roads based on a pedestrian request.

---

# Project Overview

This project was completed as part of Digital Logic Design Lab at Rutgers University.

The project involved designing a finite state machine, developing the necessary logic circuit, and constructing a physical breadboard prototype.

In addition to the lab, I designed a complete schematic on altium designer to help visualize the circuit. 

The system is designed to:

- Maintain a green light on the main road until a pedestrian request is received
- Store pedestrian requests between clock cycles
- Transition through four traffic signal states
- Control six individual traffic lights
- Interface with an external traffic signal

---

# Circuit Design

### Sequential & Combinational Logic

Two D flip-flops were used to store the current state of the controller. NAND and XOR gates determine the next state and control the individual traffic light outputs.

| State | Main Road | Cross Road |
| --- | --- | --- |
| 00 | Green | Red |
| 01 | Amber | Red |
| 10 | Red | Green |
| 11 | Red | Amber |

### Clock Generation

An LM555 timer was configured to generate a periodic clock signal with a nominal period of approximately four seconds, allowing the state machine to transition between traffic light states.

### Pedestrian Request

A cross-coupled NAND latch was implemented to store pedestrian requests between clock cycles. This allows the controller to register a button press without requiring the pedestrian to continuously hold the button.

---

# Visualizations

## Circuit Schematic

The complete traffic signal controller was designed in Altium Designer, including the clock generator, sequential logic, combinational logic, pedestrian request circuit, and external traffic signal interface.

<img width="900" alt="traffic_signal_schematic" src="Altium_Schematic.png" />

---

## Physical Hardware Implementation

The circuit was constructed on a breadboard and initially tested using individual LEDs before being connected to the external traffic signal.

<img width="750" alt="traffic_signal_hardware" src="Interface_Wire.jpeg" />

---

# External Traffic Signal Interface

A 10-pin connector was used to interface the breadboard circuit with the external traffic signal.

The interface provides power, ground, six traffic light control signals, and two pedestrian switch connections.

| Pin | Function |
| --- | --- |
| 1 | Ground |
| 2 | 5V Supply |
| 3 | Main Road Red |
| 4 | Cross Road Red |
| 5 | Main Road Amber |
| 6 | Cross Road Amber |
| 7 | Main Road Green |
| 8 | Cross Road Green |
| 9 | Normally Open Switch |
| 10 | Normally Closed Switch |

The traffic signal uses active-low logic, meaning a logic LOW activates the corresponding light. The normally open switch connection is used to register pedestrian requests.

---

# Hardware Testing & Troubleshooting

The circuit was tested in stages to verify clock generation, state transitions, pedestrian request storage, and traffic light outputs.

After connecting the circuit to the external traffic signal, voltage transients interfered with the operation of the controller causing the lights lights to flicker during state changes.

I added 0.1 µF capacitors across the power supply connections to reduce voltage fluctuations and improve circuit stability. I also added capacitor filtering into the LM555 timer circuit.

---

# Hardware Demonstrations

[View Breadboard Controller Demonstration](https://drive.google.com/file/d/1NUzczgrbPeR0e2TnQr-5IfDazUzHHADm/view?usp=sharing)

[View External Traffic Signal Demonstration](https://drive.google.com/file/d/1q50qvc-vNgHF8AK1rOHGvIhUwjYkTrlh/view?usp=sharing)

---

# Technologies & Components

- LM555 Timer
- 74LS74 D Flip-Flops
- NAND & XOR Logic Gates
- Finite State Machines
- Sequential & Combinational Logic
- Active-Low Digital Interfaces
- Power Supply Decoupling
- Altium Designer
- Breadboard Prototyping
