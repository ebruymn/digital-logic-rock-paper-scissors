# digital-logic-rock-paper-scissors
Hardware-based two-player Rock-Paper-Scissors game using digital logic circuits, Arduino, Proteus and a Python GUI.
# Digital Logic Rock-Paper-Scissors Game

## Project Overview

A hardware-based two-player Rock-Paper-Scissors game developed as part of the Digital Circuit Design Laboratory course at Hitit University.

Unlike conventional Arduino-based games, the winner is determined by physical digital logic circuits rather than software. Arduino is used for data acquisition, score tracking and communication with a Python graphical user interface.

## Technologies Used

- Digital Logic Design
- Arduino Uno
- C/C++
- Python
- Proteus
- Boolean Algebra
- Karnaugh Maps
- Serial Communication

## Hardware Components

| Component | Function |
|---|---|
| 74LS74 | D-type flip-flops for storing player selections |
| 74LS08 | AND logic operations |
| 74LS32 | OR logic operations |
| 74LS00 | NAND logic operations |
| 74LS138 | Player selection validation |
| 74HCT165 | Parallel-to-serial data conversion |
| Arduino Uno | Data acquisition and score tracking |
| LEDs and Buzzers | Visual and audio feedback |
| Push Buttons | Player inputs and reset control |
## Proteus Circuit Design

The circuit was designed and simulated in Proteus before physical implementation.

![Proteus Circuit Schematic](proteus_schematic.png)

*Figure 1. Digital logic circuit and Arduino integration.*
## System Architecture

```mermaid
flowchart TD
    A[Player 1 and Player 2 Inputs] --> B[Flip-Flops]
    B --> C[Selection Validation]
    C --> D[Digital Logic Circuit]
    D --> E[LED and Buzzer Outputs]
    D --> F[74HCT165 Shift Register]
    B --> F
    F --> G[Arduino Uno]
    G --> H[Python GUI]
```

## Working Principle

1. Each player selects rock, paper or scissors using push buttons.
2. Flip-flops store the player selections.
3. Decoder circuits validate the inputs.
4. Logic gates determine the winner.
5. LEDs and buzzers provide feedback.
6. Arduino reads the hardware signals and updates the scores.
7. The Python interface displays the selections, scores and game results.

The first player to reach three points wins the game.

## Key Features

- Hardware-based winner detection
- Invalid input prevention
- Two-player gameplay
- Real-time score tracking
- Customizable player names
- Round reset and new game functionality
- Hardware and software integration
## Hardware Implementation

The circuit was implemented on four breadboards using digital logic ICs, flip-flops, decoders and an Arduino Uno.

<p align="center">
  <img src="hardware_prototype.jpeg" width="500">
</p>

*Figure 2. Physical hardware prototype and Arduino integration.*
## Development and Testing

The circuit was designed and simulated in Proteus before being implemented on four physical breadboards.

The project combines theoretical digital circuit design with practical hardware implementation and software integration.

## Skills Developed

- Combinational and sequential circuit design
- Boolean expression simplification
- Karnaugh map analysis
- Hardware debugging
- Microcontroller programming
- Serial data communication
- Graphical user interface development

## Project Status

Physical prototype implemented.

Source code, circuit schematics and project photographs will be added to this repository.

## Project Team

- Ebru Yaman
- Bengüsu Öğüçoğlu
- İmen Bekir

## Academic Information

Hitit University

Department of Electrical and Electronics Engineering

Digital Circuit Design Laboratory

December 2026
