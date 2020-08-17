
## ❗️❗️❗️**Order PCBs from PCBWay and You will get [5$ DISCOUNT](https://www.pcbway.com/setinvite.aspx?inviteid=354368) using this link!** 10pcs PCB for 2$ only! ❗️❗️❗️

# Schematic

The basic schematic:

![](https://github.com/HomeKidd/Homekit-WS2812B-controller/raw/master/Images/Képernyőfotó%202020-04-27%20-%2010.20.28.png)

## Tools

Since these projects are involve some **soldering** I highly recommend to buy a soldering iron before starting assemble it! Personally I'm using a [10$ one](https://s.click.aliexpress.com/e/_dYdgx8W) from Aliexpress, but since I have to solder SMD parts for the PCBs I've ordered a Soldering station like in the picture 😄


[Cheap Soldering Iron](https://s.click.aliexpress.com/e/_dYdgx8W)<br/>
[Soldering Station 1](https://s.click.aliexpress.com/e/_dXBqt1n)<br/>
[Soldering Station 2](https://s.click.aliexpress.com/e/_dVWOGmN)<br/>
[Hot Air Soldering Gun](https://s.click.aliexpress.com/e/_dSfhnwg)<br/>

![](https://github.com/HomeKidd/Homekit-WS2812B-controller/raw/master/Images/H4c054335da7d4a5a8981a0c703e1d062l.jpg_350x350.jpg)

## Parts
[![Donate](https://img.shields.io/badge/Donate-PayPal-green.svg)](https://www.paypal.com/cgi-bin/webscr?cmd=_s-xclick&hosted_button_id=CEYEK69ZYG69S&source=url)<br/><br/>


These are the parts necessary for this project:
<br/><br/>

[USB TTL adapter](http://s.click.aliexpress.com/e/D43l1Z3w)<br/>
[NodeMCU](http://s.click.aliexpress.com/e/bnbID3I0) or [Wemos D1 Mini](http://s.click.aliexpress.com/e/cNs6B9UU)<br/>
~~[Logic level converter from 3.3V to 5V](http://s.click.aliexpress.com/e/32VWFbbi)~~<br/>
[Logic level converter IC](http://s.click.aliexpress.com/e/_dS1qzkw)<br/>
[WS2812B LED strip](http://s.click.aliexpress.com/e/OKwJeTQ)<br/>
[JST 3 pin female connector](http://s.click.aliexpress.com/e/C8ZBRHjE)<br/>
[5V 2-10A power supply v1](http://s.click.aliexpress.com/e/bLcZqMhE) or [5V 2-10A power supply v2](http://s.click.aliexpress.com/e/cOZG8tR2)<br/>
[Jumper cables](http://s.click.aliexpress.com/e/bL5BmYl2)<br/>

## PCB Design

I've designed a _simple_ PCB for ESP8266 boards.<br/>

_`2019-10-10` I've [updated](https://github.com/HomeKidd/Homekit-WS2812B-controller/raw/master/Images/HomeKid_WS2812B_Controller.zip) the PCB design, now its little smaller and also has two holes for M3 screws, also the power adaptor is hangs from the board (better for 3D printed case)!_<br/>

_`2019-11-26` PCB design v2.0.x! This one is bigger and has holes screws, also the power adaptor is hangs from the board and now it has 5V output if needed!_<br/>

_`2020-06-16` [PCB Design V3.x.x](https://www.pcbway.com/project/shareproject/Apple_HomeKit_ESP8266_WS2812FX_Driver.html) is here! With the latest Logic Level Converter IC recommended in [Adafruit NeoPixel Überguide](https://learn.adafruit.com/adafruit-neopixel-uberguide/the-magic-of-neopixels), support for ESP12, ESP07 and **ESP-01S** (1MB flash version!), screw terminal, onboard fuse_ <br/>

**Note:** _For controlling the LED strip, this module uses `GPIO3` (same pin as `RXD` on Wemos D1 Mini). If You are using Wemos D1 Mini or any ESP8266 board, you **must** have to use a logic level shifter. ESP8266 chips are using `3.3V` logic, but - reference to the WS2812B's datasheet - the LED strip's data line using `5V` logic with minimum of 3.5V. Without the logic level shifter the LED strip may not work properly or could be damaged!_

## PCB Design v3.x.x
**You can order PCBs or download the files from [here](https://www.pcbway.com/project/shareproject/Apple_HomeKit_ESP8266_WS2812FX_Driver.html)!**

![](https://github.com/HomeKidd/Homekit-WS2812B-controller/raw/master/Images/Homekid_NeoPixel_v3.png)
![](https://github.com/HomeKidd/Homekit-WS2812B-controller/raw/master/Images/HomeKid_NeoPixel_v3_.png)
![](https://github.com/HomeKidd/Homekit-WS2812B-controller/raw/master/Images/IMG_2827.jpg)

### Parts needed

[ESP12F/E](http://s.click.aliexpress.com/e/tYpdwzsk)<br/>
[ESP-01S (1MB flash)](http://s.click.aliexpress.com/e/_dVpczvG)<br/>
[SMD 0805 resistors](http://s.click.aliexpress.com/e/4hCSevX6)<br/>
[SMD 0805 capacitors](http://s.click.aliexpress.com/e/4gOb5eGu)<br/>
[AMS1117-3.3](http://s.click.aliexpress.com/e/25h0rqkC)<br/>
[Tactile Button](http://s.click.aliexpress.com/e/_d9EDTvG)<br/>
[2.54mm header](http://s.click.aliexpress.com/e/NN7BW6q4)<br/>
[SN74HCT125N](http://s.click.aliexpress.com/e/_dS1qzkw)<br/>
[SMD 10.5x10.5 1000uF capacitor](http://s.click.aliexpress.com/e/mcJVO79O)<br/>
[DC connector](http://s.click.aliexpress.com/e/lqaMrxXE)<br/>
[3 Pin screw terminal](http://s.click.aliexpress.com/e/_dTfgkpY)<br/>
[Fuse holder](http://s.click.aliexpress.com/e/_dYS2JQe)<br/>
[Fuse](http://s.click.aliexpress.com/e/_d81SmjG)<br/>

|  Prefix |     Value     |    Package    |
|  -------------  |  -------------  |  -------------  |
|  R1  |  10K Ω   |  SMD 0805   |
|  R2   |  10K Ω   |  SMD 0805   |
|  R3   |  470 Ω   |  SMD 0805   |
|  C1   | 100nF   |  SMD 0805   |
|  C2   |  10uF   |  SMD 0805   |
|  C3   |  10uF   |  SMD 0805   |
|  C4   |  16V 1000uF   |  SMD 10x10   |
|  U2   |  AMS1117-3.3   |  SOT223   |
|  U1   |  SN74AHCT125N   |  SOIC-14   |
|  F1   |  BLX-A Fuse holder   |  5x20mm   |
|  DC_IN   |  DC adapter   |  5.5x2.1mm jack   |
|  Button   |  Tactile Button   |  THT 6x6x14mm   |
|  Serial   |  2.54mm 4P header   | (optional)   |
|  LED   |  JST 3 pin female  | WS2812b connector   |
|  LED   |  KF3.96-3P  | screw terminal   |

### USB Type-C v3.1.0

This is the same PCB as v3.0.3, but instead of having a DC Plug (and fuse holder) it has an USB Type-C connector that supports powering up to 3Amps! Maximum USB Type-C output is 3A, which is ideal for about 50-60 LEDs _(without brightness loss)_!

_**Note:To take advantage of USB Type-C 1.5A and 3A your Type-C cable and Type-C charger MUST support 3A! Without that you'll be limited to 500mA which is NOT suitable for driving WS2812B strips! Also i'm NOT tested the Type-C version, because I have DC power supplies everywhere 😄**_

**[USB Type-C 3A cables](http://s.click.aliexpress.com/e/_dZP6i72)**<br/>
**[USB Type-C 3A chargers](http://s.click.aliexpress.com/e/_dWkTJE4)**<br/>

**You can order USB Type-C version of PCB or download the files from [here](https://www.pcbway.com/project/shareproject/Apple_HomeKit_ESP8266_WS2812FX_USB_Type_C_Driver.html)!**

[ESP12F/E](http://s.click.aliexpress.com/e/tYpdwzsk)<br/>
[ESP-01S (1MB flash)](http://s.click.aliexpress.com/e/_dVpczvG)<br/>
[SMD 0805 resistors](http://s.click.aliexpress.com/e/4hCSevX6)<br/>
[SMD 0805 capacitors](http://s.click.aliexpress.com/e/4gOb5eGu)<br/>
[AMS1117-3.3](http://s.click.aliexpress.com/e/25h0rqkC)<br/>
[Tactile Button](http://s.click.aliexpress.com/e/_d9EDTvG)<br/>
[2.54mm header](http://s.click.aliexpress.com/e/NN7BW6q4)<br/>
[SN74HCT125N](http://s.click.aliexpress.com/e/_dS1qzkw)<br/>
[SMD 10.5x10.5 1000uF capacitor](http://s.click.aliexpress.com/e/mcJVO79O)<br/>
[DC connector](http://s.click.aliexpress.com/e/lqaMrxXE)<br/>
[USB Type-C 6P connector](http://s.click.aliexpress.com/e/_d7CTRp2)<br/>

|  Prefix |     Value     |    Package    |
|  -------------  |  -------------  |  -------------  |
|  R1  |  10K Ω   |  SMD 0805   |
|  R2   |  10K Ω   |  SMD 0805   |
|  R3   |  5.1K Ω   |  SMD 0805   |
|  R4   |  5.1K Ω   |  SMD 0805   |
|  R5   |  470 Ω   |  SMD 0805   |
|  C4   | 100nF   |  SMD 0805   |
|  C3   |  10uF   |  SMD 0805   |
|  C2   |  10uF   |  SMD 0805   |
|  C1   |  16V 1000uF   |  SMD 10x10   |
|  U1   |  AMS1117-3.3   |  SOT223   |
|  U2   |  SN74AHCT125N   |  SOIC-14   |
|  Button   |  Tactile Button   |  THT 6x6x14mm   |
|  Serial   |  2.54mm 4P header   | (optional)   |
|  -   |  USB Type-C  | female 6 pin   |
|  -   |  KF3.96-3P  | screw terminal   |


https://www.pcbway.com/project/shareproject/Apple_HomeKit_ESP8266_WS2812FX_USB_Type_C_Driver.html

❗️❗️❗️**Order PCBs from PCBWay and You will get [5$ DISCOUNT](https://www.pcbway.com/setinvite.aspx?inviteid=3543687) using this link!** ❗️❗️❗️

## PCB Design v2.x.x

![](https://github.com/HomeKidd/Homekit-WS2812B-controller/raw/master/Images/pcb_front_v2.0.2.png)
![](https://github.com/HomeKidd/Homekit-WS2812B-controller/raw/master/Images/pcb_back_v2.0.2.png)

**Download v2.x.x files from [here](https://github.com/HomeKidd/Homekit-WS2812B-controller/raw/master/Images/HomeKid_NeoPixel_v2.0.2.zip)!**

## PCB Design v1.x.x


![](https://github.com/HomeKidd/Homekit-WS2812B-controller/raw/master/Images/pcb_back.png)
![](https://github.com/HomeKidd/Homekit-WS2812B-controller/raw/master/Images/pcb_front.png)


## Pinout

![](https://github.com/HomeKidd/Homekit-WS2812B-controller/raw/master/Images/pinout.jpg)

## Parts needed for PCB v1.x.x

[ESP12F/E](http://s.click.aliexpress.com/e/tYpdwzsk)<br/>
[SMD 0805 resistors](http://s.click.aliexpress.com/e/4hCSevX6)<br/>
[SMD 0805 capacitors](http://s.click.aliexpress.com/e/4gOb5eGu)<br/>
[AMS1117-3.3](http://s.click.aliexpress.com/e/25h0rqkC)<br/>
[SMD button](http://s.click.aliexpress.com/e/5xBIqlWu)<br/>
[2.54mm header](http://s.click.aliexpress.com/e/NN7BW6q4)<br/>
[BSS138](http://s.click.aliexpress.com/e/rMmcWusg)<br/>
[SMD 8x10.5 1000uF capacitor](http://s.click.aliexpress.com/e/mcJVO79O)<br/>
[DC connector](http://s.click.aliexpress.com/e/lqaMrxXE)<br/>

|  Prefix |     Value     |    Package    |
|  -------------  |  -------------  |  -------------  |
|  R1  |  10K Ω   |  SMD 0805   |
|  R2   |  10K Ω   |  SMD 0805   |
|  R3   |  10K Ω   |  SMD 0805   |
| R4   |  10K Ω   |  SMD 0805   |
|  C1   | 100nF   |  SMD 0805   |
|  C2   |  10uF   |  SMD 0805   |
|  C3   |  10uF   |  SMD 0805   |
|  C4   |  100nF   |  SMD 0805   |
|  C5   |  10V 1000uF   |  SMD 8x10   |
|  IC1   |  AMS1117-3.3   |  SOT223   |
|  Q1   |  BSS138   |  SOT23-3   |
|  U1   |  DC adapter   |  5.5x2.1mm jack   |
|  Reset   |  Tactile Touch Key   |  SMD 6.1x3.7mm   |
|  Serial   |  2.54mm 4P header   | (optional)   |
|  WS2812B   |  JST 3 pin female  | WS2812b connector   |

❗️❗️❗️**Order PCBs from PCBWay and You will get [5$ DISCOUNT](https://www.pcbway.com/setinvite.aspx?inviteid=3543687) using this link!** ❗️❗️❗️



------

[![paypal](https://www.paypalobjects.com/en_US/i/btn/btn_donateCC_LG.gif)](https://www.paypal.com/cgi-bin/webscr?cmd=_s-xclick&hosted_button_id=CEYEK69ZYG69S&source=url)