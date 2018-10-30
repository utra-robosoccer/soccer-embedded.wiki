Runtime tests involve programming code into the microcontroller and comparing the results of certain actions against known references. Before pulling a working branch into master, we perform runtime tests to check whether the functional correctness of the program has been compromised by a change. This testing is generally not exhaustive, and until we improve our runtime testing infrastructure, we will settle for testing the most important cases.

# Overview
Runtime tests have 5 major steps:
1. Compiling the program
2. Programming the executable into the microcontroller
3. Connecting the peripherals (including PC comm link)
4. Powering on the hardware
5. Talking to the embedded systems from a PC script

This page will focus on steps 2 through 5.

# Programming the Microcontroller
TODO

# Connecting the Peripherals
The PC comm link is likely the only connection that will need to be made at the time of the test. The motors and IMU generally remain connected to the PCB. The soccer-pcb repository contains the schematics and layout files for the PCB, which can be viewed with the free version of the EDA tool Eagle. At the time of this writing, the folder containing the PCB files is STM32F446RE_subcircuit.

## PC Comm via UART

## PC Comm via Ethernet
TODO (future development)

# Powering on the hardware
TODO

# Talking to the embedded systems from a PC script
## Virtual Serial Port (USB to Serial)
TODO - ROS and non-ROS versions

## Ethernet
TODO