# Stuff you need before beginning

## TOOLS
### 1. STLINK v2 (Mandatory)
> Available on aliexpress and amazon or robu.in

### 2. Soldering Tools (Mandatory) 
> Available on aliexpress and amazon or robu.in

> Should be temp controlled iron like in this [kit](https://www.amazon.ca/Soldering-Adjustable-180-480%C2%B0C-Desoldering-Tweezers/dp/B0DNPW1Z4L)

> [Flux](https://www.aliexpress.com/item/1005009860309107.html)

### 3. Screwdrivers / allen keys (Mandatory)
> Available on aliexpress and amazon or robu.in

### 4. 3D printer (Recommended)
> Available on aliexpress and amazon or robu.in

> Recommended printer Bambulab A1 mini [link](https://ca.store.bambulab.com/products/a1-mini)

### 5. Computer (Mandatory)

## PARTS 

### 1. Compatible hoverboard (Mandatory)
> Motherboard should look similar like in Home page picture and have a [STM32F103RCT6](/docs/literature/[10]_STM32F103xC_datasheet.pdf) or a [GD32F103RCT6](/docs/literature/[11]_GD32F103xx-Datasheet-Rev-2.7.pdf) MCU. Newer motherboard with plastic wheels will not have the right board. Usually the older hoverboards that you can get used will have the right motherboard. They will have a broken battery which is why they are being sold as non operational, that is what you want since you can get them for around 20 dollars and the battery is not needed.

> More Info on [Motors](https://ffbeast.github.io/docs/en/hardware_motor.html)

### 2. Arduino Pro Micro or OpenFFBoard (Mandatory)

> Pick Arduino Pro Micro if you want low cost or dual axis support

### 3. Encoder (Mandatory)

> I have seen mt6835 used or also regular encoders mounted off axis with belt, gears or rubber wheel used.

> [examples](https://www.google.com/search?newwindow=1&sca_esv=ae9ad31c0e81471d&rlz=1C1CHBF_enCA989CA989&sxsrf=AE3TifOnBPnbWt5xriJlHhhGTjkQ6GWOAw:1762568764430&udm=2&fbs=AIIjpHxU7SXXniUZfeShr2fp4giZ1Y6MJ25_tmWITc7uy4KIeioyp3OhN11EY0n5qfq-zEMZldv_eRjZ2XLYc5GnVnME7glWodDcaQwvGYJtospyF4hao4VocMoniUVvlzzwRcB_gh46MHhrDPH5NOVwPivjadeakFm05zxnpGxC0pvMBL6-v6zKyyE5nBk0bvDg1EPDxHf7xVk4s29Sxnujftn4liXpkA&q=hoverboard+wheel+encoder+mounting&sa=X&ved=2ahUKEwjLluKowOGQAxXb4skDHao0KvEQtKgLegQIJBAB&biw=1280&bih=1321&dpr=1.5#vhid=YkRudH7vlt3lAM&vssid=mosaic)

> [MT6701](https://www.printables.com/model/934160-ffbeast-encoder-assembly)

> [MT6835](https://www.printables.com/model/1380474-magnetic-encoder-mount-for-hoverboard-wheel-motor)

> [More Info](https://ffbeast.github.io/docs/en/hardware_encoder.html)

### 4. PSU (Mandatory)

> Recommended 24v to 36v 240w but will work with drawbacks from 19.5v to 48v and as low as 140w.

> XT60 Female to connect to the existing motherboard connector and connector for the psu like a barrel jack or solder the psu cable directly to xt60.

> [More Info](https://ffbeast.github.io/docs/en/hardware_PSU.html)

### 5. Brake resistor (Mandatory)

> 50w 2ohm - 10ohm recommended, will work with as low as 5w depending on application.

> For external braking option when using both axis you will need extra parts to drive the brake resistor with. 

