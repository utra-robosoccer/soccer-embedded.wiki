This page builds on top of the [previous tutorial](https://github.com/utra-robosoccer/soccer-embedded/wiki/STM32:-Communication-Between-MCU-and-PC) by extending it to run on top of FreeRTOS. FreeRTOS allows us to organize our system into tasks ("threads"), each of which are dedicated to a certain purpose. Each thread has its own execution context, timing requirements, etc. Since the L432KC only has one CPU, only one thread can execute at any given time. The FreeRTOS _scheduler_ is the algorithm that decides which task should be running. It runs periodically (e.g. 1000 times per second), triggered by a timer interrupt. In between these times that the scheduler runs, one thread is given the chance to execute; it may do so for the entire period, or it may _yield_, allowing a different thread to run.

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
- Stack Size: the amount of memory to allocate for this task. Local variables and function calls will use the stack, so make sure this is sized appropriately for the application. Failing to do so will result in a stack overflow which is a critical system fault

Let us create 3 tasks as follows:
- LED: Will service the LED state
- Rx: Will receive commands from a PC
- Tx: Will send data to a PC

**TODO: pic**

As the last step before generating code, we need to change the HAL timebase source to be something other than SysTick. We will choose TIM1 for convenience, then generate code.

**TODO: pic**

# Which Files Do I Write My Code in Now?
When we open up `main.c` now, we will see a call to `MX_FREERTOS_Init` and `osKernelStart`. After calling this latter function, things completely change as all code execution is now managed by the operating system. This means that the while loop in main.c will never be executed.

```C
int main(void)
{
...
  /* Call init function for freertos objects (in freertos.c) */
  MX_FREERTOS_Init();

  /* Start scheduler */
  osKernelStart();
  
  /* We should never get here as control is now taken by the scheduler */

  /* Infinite loop */
  /* USER CODE BEGIN WHILE */
  while (1)
  {
  /* USER CODE END WHILE */

  /* USER CODE BEGIN 3 */

  /* USER CODE END 3 */

}
```

Thus, we can head over to `freertos.c` where all the action is. The first thing to note is the threads (`osStaticThreadDef_t`) and buffers created for all the tasks (the buffers form the address space for the threads).

```C
/* USER CODE END Variables */
osThreadId LedHandle;
uint32_t LedBuffer[ 128 ];
osStaticThreadDef_t LedControlBlock;
osThreadId RxHandle;
uint32_t RxBuffer[ 128 ];
osStaticThreadDef_t RxControlBlock;
osThreadId TxHandle;
uint32_t TxBuffer[ 128 ];
osStaticThreadDef_t TxControlBlock;
```

Next we have `MX_FREERTOS_Init` which initializes the thread data structures with their entry functions, priorities, address spaces, stack size, etc. This is exactly what we configured in Cube.

```C
void MX_FREERTOS_Init(void) {
...
  /* Create the thread(s) */
  /* definition and creation of Led */
  osThreadStaticDef(Led, StartLedTask, osPriorityNormal, 0, 128, LedBuffer, &LedControlBlock);
  LedHandle = osThreadCreate(osThread(Led), NULL);

  /* definition and creation of Rx */
  osThreadStaticDef(Rx, StartRxTask, osPriorityRealtime, 0, 128, RxBuffer, &RxControlBlock);
  RxHandle = osThreadCreate(osThread(Rx), NULL);

  /* definition and creation of Tx */
  osThreadStaticDef(Tx, StartTxTask, osPriorityHigh, 0, 128, TxBuffer, &TxControlBlock);
  TxHandle = osThreadCreate(osThread(Tx), NULL);
...
}
```

Finally, we have the auto-generated `StartLedTask` function and the following user code section. For now, let's create empty functions for the Tx and Rx threads like so:

```C
void StartLedTask(void const * argument)
{

  /* USER CODE BEGIN StartLedTask */
  /* Infinite loop */
  for(;;)
  {
    osDelay(1);
  }
  /* USER CODE END StartLedTask */
}

/* Private application code --------------------------------------------------*/
/* USER CODE BEGIN Application */
void StartRxTask(void const * argument){

}

void StartTxTask(void const * argument){

}
/* USER CODE END Application */
```

For the purposes of this tutorial, we will do all the coding in these functions, in `freertos.c`. However, real projects should use several files for better organization (one of the reasons we chose the "external" task code generation option in Cube is so that we could easily implement the threads in other files).

# PC Communication
TODO

# Sharing Data Between Threads
TODO