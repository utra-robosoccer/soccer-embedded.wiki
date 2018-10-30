Runtime tests involve programming code into the microcontroller and comparing the results of certain actions against known references. Before pulling a working branch into master, we perform runtime tests to check whether the functional correctness of the program has been compromised by a change. This testing is generally not exhaustive, and until we improve our runtime testing infrastructure, we will settle for testing the most important cases.

# Overview
Runtime tests have 5 major steps:

0. Compiling the program
1. Retrieving the robot and opening it up
2. Programming the executable into the microcontroller
3. Connecting the peripherals (including PC comm link)
4. Powering on the hardware
5. Talking to the embedded systems from a PC script
6. Clean up

This page will focus on steps 1 through 6.

# Retrieving the robot and opening it up
For instructions on retrieving the robot, please ask an embedded member or lead via Slack or Messenger. To access the microcontroller for programming and testing, use a screwdriver to open up the back of the robot

# Programming the Microcontroller
TODO

# Connecting the Peripherals
The PC comm link is likely the only connection that will need to be made at the time of the test. The motors and IMU generally remain connected to the PCB. The soccer-pcb repository contains the schematics and layout files for the PCB, which can be viewed with the free version of the EDA tool Eagle. At the time of this writing, the folder containing the PCB files is STM32F446RE_subcircuit.

## PC Comm via UART
TODO: picturing showing UART pins labeled on the PCB. Explain how to connect to a USB to serial converter, and also mention native UART for the Jetson

## PC Comm via Ethernet
TODO (future development)

# Powering on the hardware
The robot should be supplied with 12.4 V. It is usually easiest to do this via a wall adapter, but a battery can also be used. Once the power supply is connected, turn it on by pressing the switch on the top of the torso.

# Talking to the embedded systems from a PC script
## Virtual Serial Port (USB to Serial)
TODO - ROS and non-ROS versions

## Ethernet
TODO - for now summarize what Robert has in the readme in the lwip folder in development/, and link to it for further details

# Clean up
Put things back the way you found them :)

Rough checklist:

0. If runtime verification failed, program the old embedded program into the microcontroller before packing up
1. Turn off robot
2. Detach programmer
3. Screw the back of the robot on
4. Put power supply, screwdriver, and programmer back
5. Put the robot back and secure the storage facility

Finally, merge the PR corresponding to the tests you ran if they were successful.