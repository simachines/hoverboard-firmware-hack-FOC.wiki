DD Wheelbase using [Arduino-FFB-wheel](https://github.com/ranenbg/Arduino-FFB-wheel)![IMG](https://raw.githubusercontent.com/SiMachines/hoverboard-firmware-hack-FOC/refs/heads/main/docs/pictures/ranen%20wheelbase.png)

- HW-PWM is default with wheelbase
- SW-PWM isn't needed unless you want to use it instead or want two inputs for joysticks etc.
- Brake resistor must be from 1 to 10 ohms. 
- Recommended psu 24v - 42v (240w)
- Minimum psu 19.5v, I used 130w but sometimes it turns off during gameplay because too weak. Also the board will not turn on from the power button with 19.5v, I have to bridge the button port contacts with something.
- For encoder mounting please check on google lots of examples
- Use 1024 ppr encoder minimum for good quality ffb
- If your using pulleys or gears make sure to multiply the ppr by the ratio and set that as ppr instead. 
- Depending on your board the hw-pwm may be on a different pin, on my gd32f103 mcu board the pin is on the right (hall phc)
- Psu is plugged in to the xt60 battery connector inplace of the battery, please be careful not to invert connections because there is no reverse polarity protection and your driver, arduino, pc etc. may get damaged

I used this [HEX](https://github.com/SiMachines/hoverboard-firmware-hack-FOC/blob/main/Arduino/hoverserial/Arduinowheelwithencoderandeeprom.hex) on the pro micro but you can download a different one from Rane's repo

Flash with [Xloader](https://github.com/ranenbg/Arduino-FFB-wheel/tree/master/XLoader). More detailed [instructions](https://github.com/ranenbg/Arduino-FFB-wheel/tree/master#firmware-upload-procedure)

You will need Rane's wheel control [software](https://github.com/ranenbg/Arduino-FFB-gui) also, these are the recommended starter settings.

![alt](https://raw.githubusercontent.com/EFeru/hoverboard-firmware-hack-FOC/23cac63d72105d313cbf6942efcfd15d7e62f2cb/docs/pictures/image.png)

