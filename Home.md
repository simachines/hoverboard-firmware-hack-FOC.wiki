Welcome to the hoverboard-firmware-hack-FOC wiki!

For the reverse-engineered schematics of the mainboard, [see](https://github.com/SiMachines/hoverboard-firmware-hack-FOC/blob/main/docs/20150722_hoverboard_sch.pdf)
 ![alt](https://raw.githubusercontent.com/SiMachines/hoverboard-firmware-hack-FOC/refs/heads/main/docs/pictures/mainboard_pinout.png)

The original Hardware supports two 4-pin cables that originally were connected to the two sideboards. They break out GND, 12/15V and USART 2 & 3 of the Hoverboard mainboard. Both USART 2 & 3 support UART, PWM, PPM, and iBUS input. Additionally, the USART2 can be used as 12-bit ADC, while USART3 can be used for I2C. Note that while USART3 (right sideboard cable) is 5V tolerant, USART2 (left sideboard cable) is **not** 5V tolerant.

Typically, the mainboard brain is an [STM32F103RCT6](/docs/literature/[10]_STM32F103xC_datasheet.pdf), however some mainboards feature a [GD32F103RCT6](/docs/literature/[11]_GD32F103xx-Datasheet-Rev-2.7.pdf) which is also supported by this firmware.

***
## Beginner Steps
### 1. Familiarize yourself with the project
### 2. [Hardware](https://github.com/SiMachines/hoverboard-firmware-hack-FOC/wiki/Hardware)
### 3. [Connections](https://github.com/SiMachines/hoverboard-firmware-hack-FOC/wiki/Connections)
### 4. [Firmware](https://github.com/SiMachines/hoverboard-firmware-hack-FOC/wiki/Firmware)
### 5. [Flashing](https://github.com/SiMachines/hoverboard-firmware-hack-FOC/wiki/Flashing)







