Welcome to the STM32ParseTextFile wiki!


###  Development board: STM32 Blue Pill.
###  Uart1 settings: (115200, None, 8, 1)

**Description:** A user posted on ST's forum, trying to read a large text file log. The user was looking for just 1 specific word.

This project will read UART string and save each character in a Character buffer from the HAL_UART_RxCpltCallback() which is set to interrupt on each character received. From a polling routine the code will parse the Character buffer and start saving the characters in a Message buffer while looking for '\n' character. Once the '\n' is received, the Message buffer pointer will increment to indicate a new message is ready to be parsed. Also from the Polling routine, the code will parse the Message buffer. 

I used Docklight to read each line of a text file and send to the STM32. For this project the code is looking for the string "PLLR1" in the text file. It will return a message indicating it found "PLLR1" in the text file and start blinking the user LED.

