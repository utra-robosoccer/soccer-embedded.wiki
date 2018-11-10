This page builds on top of the [previous tutorial](https://github.com/utra-robosoccer/soccer-embedded/wiki/STM32:-Communication-Between-MCU-and-PC) by extending the program to run on top of FreeRTOS (free real-time operating system).

# Overview: Why an OS?
An operating system (OS) is a collection of algorithms which manage the microcontroller's resources—for example, scheduling the execution of _tasks_ ("threads") on the CPU. You are probably already familiar with the idea of tasks: reading from a sensor, executing a control algorithm, listening for commands, streaming data, generating control signals, etc. For simple systems, a state machine inside a super-loop is sometimes sufficient. However, this type of program does not scale well: adding in new tasks is laborious, and it can become difficult to satisfy timing requirements.

An RTOS is one solution which makes this situation easier to manage. RTOSes provide a means by which different tasks can be created, each with their own purpose, execution context, timing requirements, etc. Perhaps the most fundamental service provided by an RTOS is a _scheduler_ for the tasks. This is the algorithm which decides which task gets to run on the CPU, and it is hooked onto a timer interrupt, causing it to run at a fixed, deterministic frequency (e.g. 1000 times per second). When a task is scheduled, it gets full access to the CPU, memory, etc. If it finishes what it needs to do before the timer interrupt is triggered, it can tell the scheduler it is done early by _yielding_, thereby allowing a different task to run for the remainder of the period. Alternatively, if it does not yield within its execution period, then it may be forcibly stopped by the scheduler when the timer interrupt is generated. This would depend on several factors, such as whether there were any higher-priority tasks ready to run, and the scheduling algorithm used. By default, FreeRTOS uses a priority-based preemptive scheduler, which means the highest-priority task that is ready to run is the one that will be scheduled.

RTOSes also come with their own sets of challenges. For example, setting task priorities incorrectly may result in an unresponsive system or task starvation, and correct synchronization and communication between tasks is nontrivial.

# FreeRTOS Configuration (Cube)
In the Configuration tab in Cube, place a check in the box under "FREERTOS" to enable it. This will create a new clickable box for FreeRTOS in the Middlewares panel in the middle of the window.

**TODO: Insert image**

Upon opening this window we are greeted with the main configuration parameters for the operating system. A few worth pointing out are:
- **USE_PREEMPTION**: if disabled, tasks will run until they block or yield (cooperative scheduling). If enabled, the scheduler will run the highest-priority task that is available until it yields. We will use *preemptive*
- **TICK_RATE_HZ**: the number of times per second the system traps into the OS to run the scheduler, service software timers, etc.
- **Memory Allocation**: determines whether your system uses the heap, and consequently which FreeRTOS APIs are compiled (static, dynamic, or both). We will use *static*

**Note**: Many embedded systems strictly use static allocation schemes, and we will do the same. The main reason is that dynamic allocation is an non-deterministic action, i.e. it can fail. It is difficult to handle such failures gracefully, and even worse, such failures many not appear for hours, weeks, or even years if they are related to heap fragmentation.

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

For the purposes of this tutorial, we will do all the coding inside these functions in `freertos.c`. However, real projects should use several files for better organization (one of the reasons we chose the "external" task code generation option in Cube is so that we could easily implement the threads in other files).

# Quick Note on APIs
Cortex Microcontroller Software Interface Standard (CMSIS) is a set standardized APIs for various types of embedded software. CMSIS-RTOS is the set of RTOS APIs, and one of the files Cube provides is the FreeRTOS implementation of these APIs. These can be accessed transparently through `cmsis_os.h`. It is suggested that these standardized CMSIS-RTOS APIs are used to improve code portability. For details, please see http://arm-software.github.io/CMSIS_5/RTOS2/html/genRTOS2IF.html

# PC Communication
Let us first include the usart header file.

```C
/* Private includes ----------------------------------------------------------*/
/* USER CODE BEGIN Includes */     
#include "usart.h"
/* USER CODE END Includes */
```

## Tx
We will begin by implementing the TX thread as it runs independently of the others. We wish for this thread to execute at a fixed frequency, namely 2 Hz, during which time the message "Hello world!" will be sent. We will use the `osDelayUntil` function ([FreeRTOS docs](https://www.freertos.org/vtaskdelayuntil.html)) to achieve this. Looking at the code below, we can see that after calling the DMA transmit function, the Tx thread will call `osDelayUntil`. This _delay_ function is not the same delay we usually think of (where the CPU wastes cycles comparing a counter to some value). Instead, _this_ delay causes the Tx thread to _yield_ ("block" itself) until the desired time of 500 ms has passed. As mentioned earlier, yielding causes the scheduler to run, thereby allowing a different thread to execute. This makes a lot of sense for a multitasking system.

```C
void StartRxTask(void const * argument){
    for(;;){
        // Need to block the Rx task since it is the highest priority. If we do
        // not do this, the Rx task will execute forever and nothing else will
        osDelay(1);
    }
}

void StartTxTask(void const * argument){
    const char msg[] = "Hello world!";
    const uint32_t TX_CYCLE_TIME = osKernelSysTickMicroSec(500000);
    uint32_t xLastWakeTime = osKernelSysTick();

    for(;;){
        // Wait for the next cycle.
        osDelayUntil(&xLastWakeTime, TX_CYCLE_TIME);

        HAL_UART_Transmit_DMA(&huart2, (uint8_t*)msg, sizeof(msg));
    }
}
```

**Note**: `osKernelSysTickMicroSec` is a macro which converts time in microseconds to OS ticks, which is what `osDelayUntil` takes in. This is good to use because it means the system will behave the same if for some reason the tick rate is changed

## Rx
We recall from the previous tutorial that circular RX DMA is a solution to the communication problem that keeps us continuously subscribed to the transmitter sending us information. As we saw with TX above, since we set the RX thread to have the highest priority, we must periodically block it so other threads can run. Given our baud rate, our buffer size needs to be at least 1/(((1/BAUD_RATE)*10) * 1000) so that we don't miss any bytes if we check every millisecond. Using this formula, we can see that for a baud rate of 230400, a buffer of 32 bytes would be perfectly sufficient if we checked every millisecond.

The idea is shown in code below; for now we take `copyCircBuffToFlatBuff` and `parse` as givens. The idea here is that we asynchronously read bytes from the UART line into the raw buffer using DMA, then periodically copy the contents to a _processing buffer_, which is then parsed to extract command information. The reason we need 2 buffers is that the DMA is could potentially start overwriting the contents of the buffer while we were processing it if we only used one. We could also just increase the size of the buffer until this could no longer happen, but it is more clear to keep them separate.

```C
typedef struct{
    const uint8_t size;
    uint8_t ihead;
    uint8_t itail;
    uint8_t* buff;
}CircBuff_t;

#define RX_BUFF_SIZE 32
void StartRxTask(void const * argument){
    const uint32_t RX_CYCLE_TIME = osKernelSysTickMicroSec(1000);
    uint32_t xLastWakeTime = osKernelSysTick();
    uint8_t raw[RX_BUFF_SIZE];
    uint8_t processingBuff[RX_BUFF_SIZE];
    CircBuff_t circBuff = {RX_BUFF_SIZE, 0, 0, raw};

    HAL_UART_Receive_DMA(&huart2, circBuff.buff, circBuff.size);
    for(;;){
        // Need to block the Rx task since it is the highest priority. If we do
        // not do this, the Rx task will execute forever and nothing else will
        osDelayUntil(&xLastWakeTime, RX_CYCLE_TIME);
        
        circBuff.ihead = circBuff.size - huart2.hdmarx->Instance->CNDTR;
        if(circBuff.ihead != circBuff.itail){
            // Copy contents from raw circular buffer to non-circular
            // processing buffer (whose contents start at index 0)
            uint8_t numBytesReceived = copyCircBuffToFlatBuff(
                &circBuff,
                processingBuff
            );

            parse(processingBuff, numBytesReceived);
        }
    }
}
```

TODO: Explain the function below, then start talking about parsing. Finish up by talking about the challenge of intertask communication, then show a solution via queues (or cmsis messages maybe?!?!?) in the last section

```C
uint8_t copyCircBuffToFlatBuff(
    CircBuff_t* src,
    uint8_t* dest
)
{
    const uint8_t BUFF_SIZE = src->size;
    const uint8_t* BUFF_PTR = src->buff;
    const uint8_t HEAD_IDX = src->ihead;
    uint8_t tailIdx = src->itail;
    uint8_t* destPtr = dest;

    uint8_t numReceived;
    if(HEAD_IDX > tailIdx){
        numReceived = HEAD_IDX - tailIdx;
    }
    else{
        numReceived = BUFF_SIZE - tailIdx;
        numReceived += HEAD_IDX;
    }

    while(tailIdx != HEAD_IDX){
        *destPtr = BUFF_PTR[tailIdx];

        ++destPtr;
        ++tailIdx;

        if(tailIdx == BUFF_SIZE){
            tailIdx = 0;
        }
    }

    src->itail = tailIdx;
    return numReceived;
}
```

# Sharing Data Between Threads
TODO