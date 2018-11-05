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

## Cube: Selecting the Development Board
First, we want to create a new Cube project for the Nucleo-L432KC development board:
1. Open Cube and select New Project
2. In the New Project window, choose the Board Selector tab and type in "nucleo-l432kc" in the search bar
3. The panel on the right will list 1 item, double-click on it and choose "Yes" when the prompt pops up asking if you'd like to initialize all peripherals to their default mode

**TODO: Insert pics**

## Cube: Project Settings
Next, we want to set up code generation & toolchain settings:
1. In the top panel, select Project -> Settings ...
2. In the project tab, choose an appropriate name and directory for the project. Also, change the toolchain to SW4STM32
3. In the code generator tab, check the option "Generate peripheral initialization as a pair of '.c/.h' files per peripheral"
4. Click OK to exit to save current settings and exit the project settings window

**TODO: Insert pics**

## Cube: Peripheral Initialization
At this point, our project is all set up and we can see Cube automatically tells us which pin is connected to the LED. Thus, this example program does not really require peripheral configuration. We can still dive a bit deeper by going to the Configuration tab and opening up the Pin Configuration window. From this window, we can change the GPIO operation frequency, default value (low or high), mode, and label. The label allows you to set an alias for the pin which you can use to make your code more readable.

**TODO: Insert pics**

## Cube: Code Generation
We can now generate the Eclipse project and peripheral initialization code. To do this, click Project -> Generate Code. Choose the option "Open Project" to open the project in the System Workbench IDE. You may need to create a new Eclipse workspace. It is suggested that you use 1 workspace for all embedded projects. You can import and remove projects from a workspace as needed to keep it organized.

**TODO: Insert pics**