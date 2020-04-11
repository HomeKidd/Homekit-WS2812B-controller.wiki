# Please note that this is still in beta!

## WS2812B Effects

Effects can be set via Eve app, but please note that its still beta! You can change effects values listed below. After turning off the LED strip the effects will be automatically turned off to its default state **Static**!

<img src="https://github.com/HomeKidd/Homekit-WS2812B-controller/raw/master/Images/ws2812_effects_setup.PNG" width="350"> <br/> 

* **0 - Static** - No blinking. Just plain old static light.
* **1 - Blink** - Normal blinking. 50% on/off time.
* **2 - Breath** - Does the "standby-breathing" of well known i-Devices. Fixed Speed.
* **3 - Color Wipe** - Lights all LEDs after each other up. Then turns them in that order off. Repeat.
* ~~**xx - Color Wipe Reverse** - Lights all LEDs after each other up. Then turns them in reverse order off. Repeat.~~
* ~~**xx - Color Wipe Inverse** - Same as Color Wipe, except swaps on/off colors.~~
* ~~**xx - Color Wipe Reverse Inverse** - Same as Color Wipe Reverse, except swaps on/off colors.~~
* **4 - Color Wipe Random** - Turns all LEDs after each other to a random color. Then starts over with another color.
* **5 - Random Color** - Lights all LEDs in one random color up. Then switches them to the next random color.
* **6 - Single Dynamic** - Lights every LED in a random color. Changes one random LED after the other to another random color.
* **7 - Multi Dynamic** - Lights every LED in a random color. Changes all LED at the same time to new random colors.
* **8 - Rainbow** - Cycles all LEDs at once through a rainbow.
* **9 - Rainbow Cycle** - Cycles a rainbow over the entire string of LEDs.
* **10 - Scan** - Runs a single pixel back and forth.
* **11 - Dual Scan** - Runs two pixel back and forth in opposite directions.
* **12 - Fade** - Fades the LEDs on and (almost) off again.
* **13 - Theater Chase** - Theatre-style crawling lights. Inspired by the Adafruit examples.
* **14 - Theater Chase Rainbow** - Theatre-style crawling lights with rainbow effect. Inspired by the Adafruit examples.
* **15 - Running Lights** - Running lights effect with smooth sine transition.
* **16 - Twinkle** - Blink several LEDs on, reset, repeat.
* **17 - Twinkle Random** - Blink several LEDs in random colors on, reset, repeat.
* **18 - Twinkle Fade** - Blink several LEDs on, fading out.
* **19 - Twinkle Fade Random** - Blink several LEDs in random colors on, fading out.
* **20 - Sparkle** - Blinks one LED at a time.
* **21 - Flash Sparkle** - Lights all LEDs in the selected color. Flashes single white pixels randomly.
* **22 - Hyper Sparkle** - Like flash sparkle. With more flash.
* **23 - Strobe** - Classic Strobe effect.
* **24 - Strobe Rainbow** - Classic Strobe effect. Cycling through the rainbow.
* **25 - Multi Strobe** - Strobe effect with different strobe count and pause, controlled by speed setting.
* **26 - Blink Rainbow** - Classic Blink effect. Cycling through the rainbow.
* **27 - Chase White** - Color running on white.
* **28 - Chase Color** - White running on color.
* **29 - Chase Random** - White running followed by random color.
* **30 - Chase Rainbow** - White running on rainbow.
* **31 - Chase Flash** - White flashes running on color.
* **32 - Chase Flash Random** - White flashes running, followed by random color.
* **33 - Chase Rainbow White** - Rainbow running on white.
* **34 - Chase Blackout** - Black running on color.
* **35 - Chase Blackout Rainbow** - Black running on rainbow.
* **36 - Color Sweep Random** - Random color introduced alternating from start and end of strip.
* **37 - Running Color** - Alternating color/white pixels running.
* **38 - Running Red Blue** - Alternating red/blue pixels running.
* **39 - Running Random** - Random colored pixels running.
* **40 - Larson Scanner** - K.I.T.T.
* **41 - Comet** - Firing comets from one end.
* **42 - Fireworks** - Firework sparks.
* **43 - Fireworks Random** - Random colored firework sparks.
* **44 - Merry Christmas** - Alternating green/red pixels running.
* **45 - Fire Flicker** - Fire flickering effect. Like in harsh wind.
* **46 - Fire Flicker (soft)** - Fire flickering effect. Runs slower/softer.
* **47 - Fire Flicker (intense)** - Fire flickering effect. More range of color.
* ~~**48**~~
* ~~**49**~~
* ~~**50**~~
* ~~**51**~~
* **52 - Circus Combustus** - Alternating white/red/black pixels running.
*  **53 - Halloween** - Alternating orange/purple pixels running.
