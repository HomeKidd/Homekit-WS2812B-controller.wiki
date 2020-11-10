# Wi-Fi Setup
[![Donate](https://img.shields.io/badge/Donate-PayPal-green.svg)](https://www.paypal.com/cgi-bin/webscr?cmd=_s-xclick&hosted_button_id=CEYEK69ZYG69S&source=url)<br/>
You must configure wifi network before adding the accessory to HomeKit. To configure Wi-Fi settings, device generates its own Wi-Fi in AP mode. You must connect to it in order to setup your Wi-Fi network.  <br/>  <br/>  Simply take your iOS device, go to Setting -> Wi-Fi, and search for an SSID called **`HomeKid-`** followed by the module's MAC address and connect to it. For security reasons the AP is **password protected**!  <br/>  <br/> 
### Default AP password: _`12345678`_ 
 <br/>   Wait a few seconds until a web appears showing you all Wi-Fi networks that the device has found. Select yours, and enter password!

**After that you can add the exact number of LEDs in your LED strip! Enter a number from 1 to 500!** Then click the **_Join button_**! The module will try to connect the selected Wi-Fi network, this will take a couple of seconds.  <br/>

_**Note:** If the given password is wrong, you can Reset the Wi-fi settings by holding the Reset button for 10sec_
 <br/> 
<br/>
<img src="https://raw.githubusercontent.com/HomeKidd/Homekit-WS2812B-controller/master/Images/ws2812_wifi_setup.PNG" width="350"> <br/> 

# HomeKit Setup

<br/>
In your iOS device, open Home App and follow normal steps to add a new accessory.<br/> Pairing setup takes about 30 seconds.

<br/><br/>
Default  HomeKit code is `021-82-017`.
<br/>
<br/>
Also You can scan this HomeKit QR code:

<br/>
<img src="https://github.com/HomeKidd/Homekit-WS2812B-controller/raw/master/Images/ws2812b_qrcode.png" width="200"> <br/>

<br/>

_**Note:** If pairing fails, you can unpower your device, repower it, and start HomeKit setup again (Wifi settings keep configured). After successful pairing the LED strip will flashing white 3 times!_
 <br/> 


# Transitions and Power Behaviour

The original Eve Light strip supports these two characteristics. With Transitions you can change the speed of the LED strip when using [WS2812FX Effects](https://github.com/HomeKidd/Homekit-WS2812B-controller/wiki/Effects)! Setting it to `Quick` will disable fading in/out and it will quickly turn on!

With Power Behaviour you can change default color when the LED strip turn on! By default it is set to `Last Used Color`, so when you turn off the LED strip it will **always** remember the last color you used! When set to `Default White`, each time you turn off the LED strip, color will go back to White!

<img src="https://github.com/HomeKidd/Homekit-WS2812B-controller/raw/master/Images/Eve_settings.PNG" width="1050"> <br/> 


# Adaptive Lighting

Adaptive Lighting can adjust the color temperature automatically throughout the day.  **This feature is not open source and only available for MFi licensees!** Due to that, this feature is currently not available and will not be available until someone reverse engineer it! Hopefully [Eve Light Strip](https://www.evehome.com/en/eve-light-strip) supports it since 2020. October so maybe possible to figure out how this works 😄  

# On For / Last On

Last On indicated when the Light Strip was last active and On For shows you the time how long the Light Strip is turned on for. 

_**Note:** Currently the current time is set via SNTP task running every minute, but the Timezone / DST cannot be adjusted currently so its maybe off! Also on first boot - until the Time task runs - maybe wring time or nothing showing up! Don't worry, its normal_ 😄 

<img src="https://github.com/HomeKidd/ESP8266-HomeKit-Irrigation-System-Eve-Aqua/raw/main/images/homddekid_aqua.PNG" width="350"> <br/>


# LED pixel count

**No longer supported since v2.1.x release setting up LED count moved to Wi-fi settings!** 😄 

~~The number of LEDs used can be changed using [Elgato EVE app](https://itunes.apple.com/app/elgato-eve/id917695792)!
LED count can be changed from 5 to 500 pixels in 5 step increments! Maximum number of LEDs are limited to 500! After you've set up the desired LED count, You have to unplug and replug the power of the LED strip!~~

_**Note:** This feature is still in beta! It may not work properly!_
 <br/> 

# Reset

### Resetting device to factory defaults <br/> 
The code has a Reset function in case of something goes wrong. Wait about 5 seconds to allow device to boot completely, and then **long press the button for at least 10sec!** <br/>

_**Note:** Single pressing the same button will toggle the LED strip ON or OFF_
 <br/><br/>
All configured settings has been removed and device is restarting. This removes HomeKit and Wi-Fi settings, and your device will go to Access Point mode next time in order to reconfigure Wi-Fi.



### Reconnecting to Wifi network <br/>

If wifi network becomes unreachable, device will keep searching Wi-Fi automatically until it can connect again when Wi-Fi becomes available.


 <br/> <br/>
`If your ESP8266 module doesn't have physical button attached, you can use jumper wires to connect GPIO0 and GND for 10 seconds.`
<br/>
<br/>

_**Note:** Resetting the accessory **may not** remove it from the Home app, you need to do it manually after resetting! Before resetting the LED strip will flashing red 3 times, which indicates the start of Reset process!_
 <br/> 
<br/>

[![paypal](https://www.paypalobjects.com/en_US/i/btn/btn_donateCC_LG.gif)](https://www.paypal.com/cgi-bin/webscr?cmd=_s-xclick&hosted_button_id=CEYEK69ZYG69S&source=url)