This page lists some basic requirements in the style of FURPS+. In this document, "PC" refers to the embedded computing solution which runs the AI, computer vision, and control systems code. The PC is managed by the high-level software team, from which the embedded team is separate.

# Functional
Requests are initiated by the PC.
1. Must move each actuator to its goal position upon request
2. Must transmit sensor data to the PC upon request
2. Any activities independent of PC communication must function with or without a connection to the PC

# Reliability
1. Must implement a hard fault handler that is capable of restoring the system to a working state
2. Time-critical functions must meet their deadlines
3. Must be impossible for the software to hang

# Support
1. All code written by the embedded systems team should be fully-documented using Doxygen
2. All files written by the embedded systems team must contain a Doxygen-style comment with the @file and @author data supplied

# Performance
1. Must be capable of moving all motors to their goal positions and transmitting _fresh_ sensor data to the PC in less than 10 milliseconds (less than 5 milliseconds is preferred). Let _fresh_ indicate data that is no older than 2 milliseconds

# Implementation
1. Must use C++ as the application code language
2. Must use FreeRTOS for multithreading capabilities
3. Must use ST's HAL libraries for interfacing with hardware modules on microcontroller, unless there is an issue in which case a workaround can be reviewed and implemented post-approval and documentation

# Interface
1. TODO: Requirements for the PC communication interface go here, as well as which data the embedded systems need to be capable of sending back to the control systems, and which commands the embedded systems need to be able to respond to