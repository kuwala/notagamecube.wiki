Welcome to the notagamecube wiki!
The plan is to have a cube with buttons on it that also light up. Sketches and Prototype pictures coming soon.
Kind of like modern Rubix cube but with each button/light being individually RGB addressable. Pressing the buttons would trigger some kind of motion of the digital light under that button. Either toggling it on of or moving that row of lights or animating the face. 

The finished device should be very minimal just lights and buttons evenly spaced on a cube's 6 faces/sides. Maybe accelerometer/gyro controls and some sounds too. The teensy is a perfect micro controller for this lots of room for buttons and 5v compatible for NeoPixel leds, also it can do sound and is generally more powerful than an arduino.

The Device is designed more of a console for mini games than just a game itself. Picking it up and turning it on will allow you to select a game to load. The games are puzzle games or sound rhythm games, or memory matching games. Games with an emphasis on simple designs where lots of buttons and leds can be used. We will make an open source API for easily creating games with. So that us and others can easily add games to the device.


## Development Board 1
1 Mock face/side for the cube. With lights and buttons separated out from each other for ease of hardware editing. All on top of a breadboard with a teensy on it. For each of connections to Computer to edit code.
* 4x4 Button array
* 4x4 NeoPixel Grid
* Teensy 3.2
* All bound on top of a $5 Breadboard 
* ~$35 per dev board 1 option A

# --- Long term options ---

## Hardware Build Option A (Homebrew)
Longer to develop, cheap because I own a lot of the parts, or will make my own boards. 
* $3 4x4 button array (own 1)
* $10 4x4 Neopixel grid. (own 1) (cheaper to make one)
* $1.22 [MCP23017 Port expander chip](https://www.taydaelectronics.com/mcp23017-16-bit-i-o-expander-with-i2c-interface-ic.html) (own 2)
* $1.20 for 16 [Tactile Switchs](http://www.taydaelectronics.com/tact-switch-12-12mm-4-3mm-through-hole-spst-no.html) (own bunch)

* ~$35 per dev board 1 option A


## Hardware Build Option B (Adafruit)
Use Adafruit parts it will be quicker look nicer but cost more money, not as flexible.
Biggest con is that the LEDs are only single color and not dimmable.
Per side prices:
* $15 for 4x4 button led pcb
* $5 4x4 button pads
* $~2 for leds
* ($22 per side * 6 sides) + $20 teensy + some kind of housing
* [Adafruit 4x4 PCB](https://www.adafruit.com/product/1616)
* [Adafruit 4x4 Elastomer Keypad](https://www.adafruit.com/product/1611)
* ~$50 per dev board 1 option B


