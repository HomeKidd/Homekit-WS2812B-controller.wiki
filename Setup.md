# Wi-Fi Setup

_Work in progress_

# HomeKit Setup

Default  HomeKit code is `021-82-017`.

<img src="https://github.com/HomeKidd/Homekit-WS2812B-controller/raw/master/Images/ws2812b_qrcode.png" width="200"> <br/>

_After successful pairing the LED strip will flashing white 3 times!_

_Work in progress_

# Reset

#### The code has a Reset function in case of something goes wrong. <br/> 

**Long pressing the button for at least 10sec will reset both Wi-Fi and HomeKit configuration!** After resetting the module, You need to reconfigure Wi-Fi settings and add the accessory to HomeKit again! Resetting the accessory **will not** remove it from the Home app, you need to do it manually after resetting!
 <br/> <br/>
If your ESP8266 module doesn't have physical button attached, you can use jumper wires to connect `GPIO0` and `GND` for 10 seconds.
<br/>
<br/>
_Before resetting the LED strip will flashing red 3 times, which indicates the start of Reset process!_

_Work in progress_