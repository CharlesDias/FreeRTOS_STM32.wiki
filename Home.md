# FreeRTOS_STM32

## Overview

The goal is to reproduce some examples following the **Mastering the FreeRTOS Real Time Kernel**, sometimes tiny adaptations can be made for fit in the version the tools. The PDF is available in the link https://www.freertos.org/Documentation/RTOS_book.html

Any specific project will be found here, only code to explore the essential features of the FreeRTOS.

Every things project was created by Charles Dias.

## Tools used

- FreeRTOS v10.0.1
- STM32CubeMx 5.1.0
- Atollic Studio 9.3

## List of Examples
- [[Example 1. Creating tasks|Hands-On_Ex_1]]

# Hands-On_Ex_1

## Example 1. Creating tasks

This example is based on the Hans **Mastering the FreeRTOS Real Time Kernel** Example 1, Chapter 3.

### Note
- The function vPrintString() was changed by HAL_UART_Transmit(); 

## Explanation

How we can see in the figure below, Task 1 starts in 101,192 ms and send the name of Task by UART call the function HAL_UART_Transmit. The total time for transfer the message is almost 1,7ms. Consequently, the time slice is not enough to finish the message before the Scheduler has preempted Task 1. However, when Task 2 run and try to send the name of the task by call function HAL_UART_Transmit, the resource UART has been blocked (locked) by Task 1, and Task 2 is switching out.
![Hands-On_Ex1_Task_1](https://github.com/CharlesDias/FreeRTOS_STM32/blob/master/Figures/Hands-On_Ex1/Hands-On_Ex1_Task_1.png)

![Hands-On_Ex1_Task_2](https://github.com/CharlesDias/FreeRTOS_STM32/blob/master/Figures/Hands-On_Ex1/Hands-On_Ex1_Task_2.png)