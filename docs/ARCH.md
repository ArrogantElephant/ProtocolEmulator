# Protocol Emulator Architecture Specification



``
The challenge

Design an open-source, general-purpose protocol emulator ASIC.
``
``
A protocol emulator is a small chip built to do exactly that: a tiny CPU with an instruction set designed for reading pins, writing pins, counting cycles, and hitting timing precisely enough that you can implement a real protocol in firmware rather than in fixed logic
``
``
The goal isn’t to put a UART block, an SPI block, and an I2C block on one die and call it done. Your chip should be reprogrammable enough to support new protocols after fabrication, within its timing and I/O constraints.
``

----------------------------
|  Communication Protocol  |
----------------------------
| Hardware Access Protocol |
----------------------------
|      Monitor Module      |
----------------------------
|    PIO State Machines    |
----------------------------
|        Resources         |
----------------------------

## Communication Protocol
Protocols like SPI, UART and USB, they are mainly to be able to interact with
the device, the driver will translate any information recieved on the device
into a format that aligns with the 'Hardware Access Protocol'.

## Hardware Access Protocol
The device will understand a set number of commands, these commands range from
flashing the device, streaming data into a shared buffer between the host
computer and the device (both ways), querying the hardware state and any other
functions.
Think of it like an advanced debugging interface.

## Monitor Module (maybe rename)
The main state machine of the device, this simply access all signals within the
device and processes the commands specified by the 'Hardware Access Protocol'.

## PIO (Programmable Input/Output) State Machines
The programmable state machines that allow for protocol emulation, these will
follow as similar design as the rp2040 PIO.
The key addition will be the configurable nature of these PIOs.
Allowing the programmer to specify the resources allocated to each PIO
statemachine will allow for greater flexibility without much additional die
consumption.
This will enable the developer to target more complex protocols.

## Resources
These will be the resources used by the PIOs, the idea is that they will be
a pool of resources and the developer will be able to allocate them using
a config file defining the PIO during runtime.
This should be much like an FPGA.

## Specification 01
First silicon
Single-Core PIO

Foundation architecture

A minimal programmable protocol execution engine.

    One execution engine.
    One state machine.
    Custom instruction set.
    32-bit datapath.
    GPIO control and sampling.
    TX/RX FIFOs.
    Host management interface.
    Fixed hardware resources.

Objective: Prove that the architecture works within the 8×4 Tiny Tapeout allocation.

## Specification 02
Second generation
Multi-Core PIO

Parallel execution architecture

Expand the first architecture to support multiple independent protocol execution engines.

    Multiple execution engines.
    Independent program counters.
    Independent execution state.
    Shared or partitioned instruction memory.
    Inter-engine synchronisation.
    Shared data interfaces.
    Centralised management.

Objective: Execute multiple protocols concurrently.

## Specification 03
Advanced architecture
Resource-Configurable PIO

Flexible hardware architecture

Introduce dynamic resource allocation and configurable hardware connectivity.

    Configurable execution resources.
    Shared resource pools.
    Programmable GPIO routing.
    Configurable FIFO allocation.
    Shared counters and timers.
    Resource arbitration.
    Runtime configuration.
    Hardware resource isolation.

Objective: Create a flexible protocol emulation platform with resource allocation for 
runtime PIO state machine specification

## Specification Iteration 
Each specification is a building block of the next.
Spec 2 extends spec 1 by adding more execution engines.
Spec 3 extends spec 2 by allowing the user to define how PIO resources are
allocated.

## Shared Architecture
All three specifications should define the following common subsystems:

|--------------------------|-----------------------------------|
|Subsystem                 | Purpose                           |
|--------------------------|-----------------------------------|
| Communication interface  | External device communication     |
| Hardware Access Protocol | Standardised host commands        |
| System Controller        | Device management and coordination|
| PIO execution engine     | Protocol instruction execution    |
| GPIO subsystem           | Physical pin access               |
| Data subsystem           | FIFOs and shared buffers          |
| Timing subsystem         | Counters, clocks and delays       |
| -------------------------------------------------------------|
