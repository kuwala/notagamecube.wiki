Welcome to the notagamecube wiki!
The plan is to have a cube with buttons on it that also light up.
Kind of like Rubix cube but with each button/light being individually RGB addressable.

The device should be very minimal just lights and buttons nothing else. Maybe accelerometer/gyro controlls.
The Device is more of a console for mini games. They can be puzzle games or sound rythm games.

## Hardware Build Option A
Longer to develop, cheap because I own a lot of the parts, 
* 4x4 button array
* 4x4 Neopixel grid.
* $1.22 [MCP23017 Port expander chip](https://www.taydaelectronics.com/mcp23017-16-bit-i-o-expander-with-i2c-interface-ic.html)
* $1.20 for 16 [Tactile Switchs](http://www.taydaelectronics.com/tact-switch-12-12mm-4-3mm-through-hole-spst-no.html)


## Hardware Build Option B
Use Adafruit parts it will be quicker look nicer but cost more money, not as flexible.
Biggest con is that the LEDs are only single color and not dimmable.
Per side prices:
* $15 for 4x4 button led pcb
* $5 4x4 button pads
* $~2 for leds
* ($22 per side * 6 sides) + $20 teensy + some kind of housing
* [Adafruit 4x4 PCB](https://www.adafruit.com/product/1616)
* [Adafruit 4x4 Elastomer Keypad](https://www.adafruit.com/product/1611)


