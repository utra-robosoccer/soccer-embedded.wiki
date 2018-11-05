This page walks through the process of creating microcontroller projects using the Cube and System Workbench flow.

# Overview of the Tools
## Cube
Cube is graphical tool that helps us initialize our microcontroller peripherals (e.g. ADCs, timers, communication modules). As per our configuration, Cube generates peripheral initialization code that uses ST's hardware abstraction layer (HAL) API. It is a nice convenience, but you'll find that you'll still need access to datasheets for the microcontroller and the development board you're using. For example, although you can configure timer prescalers and preload values in Cube, you'll need to use the microcontroller's datasheet to find which clock domain drives the timer. Similarly, you'll need to look at your development board's datasheet to figure out how the microcontroller pin names map to the development board pin names.

To download Cube:
1. Go to https://www.st.com/en/development-tools/stm32cubemx.html
2. At the bottom of the page click "Get Software". Login or register as needed
3. The download should automatically begin; if not, repeat the process once logged in

## System Workbench
System Workbench is where the programming happens. It is an Eclipse-based IDE, and it comes with all the tools required to program and debug STM32 microcontrollers.

To download System Workbench:
1. Go to http://www.openstm32.org and create an account
2. Go to http://www.openstm32.org/Downloading%2Bthe%2BSystem%2BWorkbench%2Bfor%2BSTM32%2Binstaller
3. Choose the appropriate installer for your system (note: the Windows version is compatible with Windows 10)

# Creating Your First Project
This tutorial will demonstrate how to use Cube and System Workbench to create a LED blinking program for a STM32L432KC microcontroller on a Nucleo-L432KC development board.

TODO