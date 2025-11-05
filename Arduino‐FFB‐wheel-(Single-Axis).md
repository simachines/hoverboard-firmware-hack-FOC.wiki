DD Wheelbase using [Arduino-FFB-wheel](https://github.com/ranenbg/Arduino-FFB-wheel)![IMG](https://raw.githubusercontent.com/SiMachines/hoverboard-firmware-hack-FOC/refs/heads/main/docs/pictures/ranen%20wheelbase.png)

- HW-PWM is default with wheelbase
- SW-PWM isn't needed unless you want to use it instead or want two inputs for joysticks etc.
- Brake resistor must be from 1 to 10 ohms. 
- Recommended psu 24v - 36v 
- For encoder mounting please check on google lots of examples
- Use 1024 ppr encoder minimum 
- Depending on your board the hw-pwm may be on a different pin, on my gd32f103 mcu board the pin is on the right (hall phc)
- Psu is plugged in where battery normally connects, please be careful not  to invert connections because there is no reverse polarity protection and your driver, arduino, pc etc. may get damaged

I used this hex on the pro micro  [HEX](https://github.com/SiMachines/hoverboard-firmware-hack-FOC/blob/main/Arduino/hoverserial/Singleaxisencoderpromicrowitheeprom.hex)

Flash with [Xloader](https://github.com/ranenbg/Arduino-FFB-wheel/tree/master/XLoader)

More [info](https://github.com/ranenbg/Arduino-FFB-wheel/tree/master/XLoader)