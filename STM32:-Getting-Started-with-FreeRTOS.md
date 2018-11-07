This page builds on top of the [previous tutorial](https://github.com/utra-robosoccer/soccer-embedded/wiki/STM32:-Communication-Between-MCU-and-PC) by extending it to a multithreaded environment.

# FreeRTOS Configuration (Cube)
In the Configuration tab in Cube, place a check in the box under "FREERTOS" to enable it. This will create a new clickable box for FreeRTOS in the Middlewares panel in the middle of the window.

**TODO: Insert image**

Upon opening this window we are greeted with the main configuration parameters for the operating system. A few worth pointing out are:
- **USE_PREEMPTION**: if disabled, tasks will run until they block or yield (cooperative scheduling). If enabled, the scheduler will run the highest-priority task that is available. Typically we use preemptive 
- **TICK_RATE_HZ**: the number of times per second the system traps into the OS to run the scheduler, service software timers, etc.
- **Memory Allocation**: determines whether your system uses the heap, and consequently which FreeRTOS APIs are compiled (static, dynamic, or both)

**TODO: Insert image**