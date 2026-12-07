# Single-Core PIO

Objective: Prove that the architecture works within the 8×4 Tiny Tapeout allocation.

## Contents
- [1. Introduction             - Purpose and design objectives](#introduction)
- [2. Scope                    - Included and excluded functionality](#scope)
- [3. System architecture      - Block diagrams and subsystem relationships](#system-architecture)
- [4. Communication interfaces - External interfaces](#communication-interfaces)
- [5. Hardware Access Protocol - Command definitions](#hardware-access-protocol)
- [6. System Controller        - Control and management logic](#system-controller)
- [7. PIO architecture         - Execution engines and instructionsets](#pio-architecture)
- [8. Resources                - GPIO, memory, FIFOs, counters](#resources)
- [9. Timing architecture      - Clocking and deterministic execution](#timing-architecture)
- [10. Configuration           - Loading and configuration mechanisms](#configuration)
- [11. Hardware constraints    - Area, pins, clock and physical limitations](#hardware-constraints)
- [12. Verification            - Simulation and hardware tests](#verification)
- [13. Future extensions       - Compatibility and expansion](#future-extensions)

## Introduction
This design will serve as the foundation for the project, the idea is to
complete the workflow for the emulator including only one PIO block.

This will allow us to gauge the difficulty of the project and the size
constraints imposed by the tiny-tapeout allocation.

The design will consist of four main layers,
- Host Interface
- Hardware Access Protocol
- System Controller
- Programmable Input/Output State Machine

## Scope

A minimal programmable protocol execution engine.

- One execution engine.
- One state machine.
- Custom instruction set.
- 32-bit datapath.
- GPIO control and sampling.
- TX/RX FIFOs.
- Host management interface.
- Fixed hardware resources.

## System architecture


## Communication interfaces

The communication interfaces will be the method by which the host machine will
be able to interact with the protocol emulator.

The connections we are designing for are the following:

| Protocol | Functionality                            |
|----------|------------------------------------------|
| JTAG     | Hardware access and issuing commands     |
| SPI      | Bulk data transfers to and from emulator |

The host will send commands over using these protocols, these are then
translated into a format that the System Controller will be able to understand
which is the Hardware Access Protocol.

## Hardware Access Protocol

The data from the communication interfaces is translated into actionable
commands fit for the System Controller.

The current commands consist of the following:

| Command            | Action                                           |
|--------------------|--------------------------------------------------|
| RetrieveState      | Retrieve current emulator state                  |
| ProgramPIO         | Load program into PIO memory                     |
| StreamDataToPIO    | Stream data to PIO for transmission              |
| ReceiveDataFromPIO | Receive data stream from PIO                     |
| DebuggingCommands  | breakpoint, watchpoint, waveform generator, etc. |

After they have been translated the System Controller will execute and transmit
the results back to the host.

## System Controller
 
The System Controller is the main state machine of the emulator.
This SM manages the behaviour of the emulator and allows the host to interact
with the PIOs.

## PIO architecture

The PIOs are the main functionallity that we are enabling.
These are programmable input/output machines.
Each PIO has its own set of registers and program memory, it executes the
program within its memory which causes it to enable and disable the connected
GPIO pins to emulate different protocols.

## Resources
These are the resources used by the PIOs, this means FIFOs, program memory,
etc.

## Timing architecture
The timing architecture needs special attention, to be able to effectively
emulate protocols you need careful timing, incorrect timing will lead to
misunderstanding and failure.

## Configuration
## Hardware constraints
## Verification
## Future extensions
