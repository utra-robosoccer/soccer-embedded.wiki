This page builds on top of the [previous tutorial](https://github.com/utra-robosoccer/soccer-embedded/wiki/STM32:-Communication-Between-MCU-and-PC) by extending it to a multithreaded environment.

# FreeRTOS Configuration (Cube)
In the Configuration tab in Cube, place a check in the box under "FREERTOS" to enable it. This will create a new clickable box for FreeRTOS in the Middlewares panel in the middle of the window.

**TODO: Insert image**

Upon opening this window we are greeted with the main configuration parameters for the operating system. A few worth pointing out are:
- **USE_PREEMPTION**: if disabled, tasks will run until they block or yield (cooperative scheduling). If enabled, the scheduler will run the highest-priority task that is available. Typically we use preemptive 
- **TICK_RATE_HZ**: the number of times per second the system traps into the OS to run the scheduler, service software timers, etc.
- **Memory Allocation**: determines whether your system uses the heap, and consequently which FreeRTOS APIs are compiled (static, dynamic, or both).

Many embedded systems strictly use static allocation schemes, and we will do the same. The main reason is that dynamic allocation is an non-deterministic action, i.e. it can fail. It is difficult to handle such failures gracefully, and even worse, such failures many not appear for hours, weeks, or even years if they are related to heap fragmentation. **So change the memory allocation scheme to static**.

**TODO: Insert image**

The next tab, Include parameters, allows us to enable/disable certain FreeRTOS functions (another compile-time thing). One that has good utility is `vTaskDelayUntil`.

Heading over to the Tasks and Queues tab, we can see that we're able to create new tasks to run on the RTOS directly through Cube. This can also be done in code, but for now we'll stick with Cube. Some main task parameters are:
- Task Name: the identifier for the task. Useful when referring to tasks in design documents
- Priority: how important the task is relative to others. This is a _very_ important parameter as it directly impacts when the task will get run
- Stack Size: the amount of memory to allocate for this task. Local variables and function calls will use the stack, so make sure this is sized appropriately for the application to avoid stack overflows (which lead to a _hard fault_)
TODO