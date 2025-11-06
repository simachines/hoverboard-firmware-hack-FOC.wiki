### Flash the Firmware

- Discoconnect psu from driver
- Unlock and erase MCU if first time flashing see [Instructions](https://github.com/EFeru/hoverboard-firmware-hack-FOC/wiki/How-to-Unlock-MCU-Flash) and [this](https://github.com/lucysrausch/hoverboard-firmware-hack/wiki/Build-Instruction:-TranspOtter#41-mainboard) also looks useful 
- Create fork and modify the Battery Configuration at least for your supply voltage. 
- Github will build, click Actions, latest workflow run and when its done building you will be able to download a zip which contains a bin file, flash that with stlink utility
- Alternatively open project in vscode, change what you need and upload from there
- Compiling [Instructions](https://github.com/EFeru/hoverboard-firmware-hack-FOC/wiki/Compiling-and-flashing-the-firmware)
---