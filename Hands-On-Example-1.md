# Example 1. Creating tasks

This example is based on the Hans **Mastering the FreeRTOS Real Time Kernel** Example 1, Chapter 3.

## Code
Definition and creation of Task 1 and Task 2 
````
/* definition and creation of Task1 */
osThreadDef(Task1, vTask1, osPriorityNormal, 0, 128);
Task1Handle = osThreadCreate(osThread(Task1), NULL);

/* definition and creation of Task2 */
osThreadDef(Task2, vTask2, osPriorityNormal, 0, 128);
Task2Handle = osThreadCreate(osThread(Task2), NULL);
````
Call function for Task 1
````
void vTask1(void const * argument)
{
	/* USER CODE BEGIN vTask1 */
	const char *pcTaskName = "Task 1 is running\r\n";

	/* Infinite loop */
	for(;;)
	{
		HAL_UART_Transmit(&huart2, (uint8_t *)pcTaskName, (uint16_t)strlen(pcTaskName), HAL_MAX_DELAY);
		osDelay(100);
	}
	osThreadTerminate(NULL);
	/* USER CODE END vTask1 */
} 
````
Call function for Task 2
````
void vTask2(void const * argument)
{
	/* USER CODE BEGIN vTask2 */
	const char *pcTaskName = "Task 2 is running\r\n";

	/* Infinite loop */
	for(;;)
	{
		HAL_UART_Transmit(&huart2, (uint8_t *)pcTaskName, (uint16_t)strlen(pcTaskName), HAL_MAX_DELAY);
		osDelay(100);
	}
	osThreadTerminate(NULL);
	/* USER CODE END vTask2 */
}
````

Whole code in [Hands-On_Ex_1](https://github.com/CharlesDias/FreeRTOS_STM32/tree/master/Hands-On_Ex1)

# Explanation

How we can see in the figure below, Task 1 starts in 101,192 ms and send the name of Task by UART call the function HAL_UART_Transmit. The total time for transfer the message is almost 1,7ms. Consequently, the time slice is not enough to finish the message before the Scheduler has preempted Task 1. However, when Task 2 run and try to send the name of the task by call function HAL_UART_Transmit, the resource UART has been blocked (locked) by Task 1, and Task 2 is switching out as we can see below.

![Hands-On_Ex1_Task_1](https://github.com/CharlesDias/FreeRTOS_STM32/blob/master/Figures/Hands-On_Ex1/Hands-On_Ex1_Task_1.png)


When the message sent by Task 1 finished the resource UART is unblocked, and Task 2 will be able to send the message.

![Hands-On_Ex1_Task_2](https://github.com/CharlesDias/FreeRTOS_STM32/blob/master/Figures/Hands-On_Ex1/Hands-On_Ex1_Task_2.png)