For the reverse-engineered schematics of the mainboard, [see](https://github.com/SiMachines/hoverboard-firmware-hack-FOC/blob/main/docs/20150722_hoverboard_sch.pdf)
 ![alt](https://raw.githubusercontent.com/SiMachines/hoverboard-firmware-hack-FOC/refs/heads/main/docs/pictures/mainboard_pinout.png)

The original Hardware supports two 4-pin cables that originally were connected to the two sideboards. They break out GND, 12/15V and USART 2 & 3 of the Hoverboard mainboard. Both USART 2 & 3 support UART, PWM, PPM, and iBUS input. Additionally, the USART2 can be used as 12-bit ADC, while USART3 can be used for I2C. Note that while USART3 (right sideboard cable) is 5V tolerant, USART2 (left sideboard cable) is **not** 5V tolerant.

Typically, the mainboard brain is an [STM32F103RCT6](/docs/literature/[10]_STM32F103xC_datasheet.pdf), however some mainboards feature a [GD32F103RCT6](/docs/literature/[11]_GD32F103xx-Datasheet-Rev-2.7.pdf) which is also supported by this firmware.

## Wiring Guide

### Encoder Connections

**For ONE_AXIS_VARIANT (Right motor - ENCODER_X):**
- Connect encoder channels A and B to the left HALL port HALL B(PB6) and HALL A(PB7) 
- Ensure proper encoder power supply, connect to GND pin and 5V pin on same port

**For TWO_AXIS_VARIANT:**
- ENCODER_X: Right motor encoder → Same as one axis
- ENCODER_Y: Left motor encoder → HALL A(PB5) and PB4( PB4 is exposed as a pin on the microcontroller, you have to use a high awg wire to connect to it and glue the wire to the board to prevent it breaking off. Leave a bit of excess and wrap it around something on the board for mechanical anchoring)(PB4 is not 5V tolerant but I have set it as floating digital input so it shouldn't be an issue but if you want add a voltage divider like on the other pins)

### Brake Resistor Connections
- Use high-wattage resistor (minimum 5W, usually recommended 50w for typical applications but I haven't face any issues yet with just 5W for ffb wheelbase)
- From 1 ohm to 10 ohm. 

**Internal Brake (`INTBRK_L_EN`):**
- Connect brake resistor between motor driver phase A and GND
- CAUTION Left motor must be disabled and INTBRK_L_EN MUST be enabled otherwise you will cook the brake resistor and could get hot enough to start fire and burn if touched

**External Brake (`EXTBRK_EN`):**
- USE Left Sideboard(uart) port, outputs 3.3v on PA2 as control pin
- Needs additional mosfet and gate capable which supports your psu voltage with 1.5x safety factor, you an use the 15v pin for the gate driver
- Connect one side of the resistor to mosfet, and other side to V+ of psu. connect other side of the mosfet to psu ground. 
- Alternate use a integrated driver like bts7960 if it supports your psu voltage for example 24v

### Control Input Connections

**Hardware PWM (`HW_PWM`):**
- Left Hall Port HALL A (PB5)

**Software PWM (`SW_PWM_RIGHT`):**
- Right sideboard port pins PB10 and PB11 (5V tolerant)
- Left sideboard port pins PA2 and PA3 (Not 5V tolerant)
---

## Troubleshooting

For more info [see](https://github.com/EFeru/hoverboard-firmware-hack-FOC/wiki/Troubleshooting)

### Driver not turning on
- Turn on button doesnt turn on driver if supply under 24v
- I use something metallic like a allen key and jiggle it between the pins a bit when using 19.5v supply (Do not use under 19v supply)

### Driver turning off right away
- Supply voltage under 18v or battery voltage not set (check quick start instructions)
- Supply voltage above 50v max
- No firmware flashed
- Shorted Mosfet

### Motor not turning or cogging
- Check ENCODER PPR is set correctly in setup 
 
### Motor not turning under its own power and making a electrical noise when turned
- Triggered Voltage or current protection limits
---