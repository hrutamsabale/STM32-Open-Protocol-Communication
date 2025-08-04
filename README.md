**Objective:** To toggle the on-board LEDs at user-specified delay (1ms - 9999ms)



**Process:**



1. The user sends a message over UART to NUCLEO-H563ZI (through a Serial monitor like QCOM1.6).



2\. The specified LED toggles at the specified delay.



3\. An acknowledgement is received on the serial monitor specifying what LEDs will blink and at what delay.



**Peripheral Pins:**



*NUCLEO-H563ZI:* UART2 - PD5(TX) and PA3(RX)



**Connections:**



*TTL:* 1) GND -> NUCLEO-H563ZI1 GND

     2) RXD -> NUCLEO-H563ZI PD5

     3) TXD -> NUCLEO-H563ZI PA3



*NUCLEO-H563ZI:* 1) PA3 -> TXD TTL

 	       2) PD5 -> RXD TTL

 	       3) GND -> GND TTL





**OPEN-PROTOCOL:**



1. The string message is 15 characters long.
2. Each character in the first 3 characters defines if the respective LED needs to be toggles (0 - No Toggling, 1 - Toggle)
3. The characters 4 through 7 specify the toggle delay for LED1.
4. The characters 8 through 11 specify the toggle delay for LED2.
5. The characters 12 through 15 specify the toggle delay for LED3.
6. The delay can be between 1ms to 9999ms (including both)



Examples:



1. 001000000000500 - Toggles LED 3 at 500ms (0500).



2\. 101100000005000 - Toggles LED 1 at 1000ms and LED3 at 5000ms



3\. 111010005000700 - Toggles LED1 at 100ms (0100), LED2 at 500ms (0500), and LED3 at 700ms (0700)



4\. 000111111111111 - NO TOGGLING TAKES PLACE



5\. 111000000000000 - NO TOGGLING TAKES PLACE



**NOTES:**



1. Different delay can be set for each LED.



2\. The message has to follow a protocol.



3\. If the toggle state for an LED is set as 0 (No Toggling), delay is DON'T CARE.

