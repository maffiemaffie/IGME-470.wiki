# Week 1

# Week 2
> [!NOTE] 
> On Blog docs:
> Use videos to show interactive parts!! Don't say "then the light blinked" and not show the light blinking :(

## Writing Arduino code!
Arduino sketches have two main functions: `setup()` and `loop()`. 
- `setup()`: runs once at the start of the program.
- `loop()`: runs continuously once `setup()` has finished.

### Digital Pins
- Are one of two states, `HIGH` or `LOW`!
- Can act as inputs or outputs using the `pinMode()` function.

> [!TIP]
> #### pinMode(pin, mode)
> Pins can be set to input or output mode using the `pinMode()` function.
> `pinMode(13, OUTPUT)` tells the Arduino to use pin 13 as an output.
> 
> #### digitalWrite(pin, value)
> Digital output pins can be set using the `digitalWrite()` function.
> `digitalWrite(13, HIGH)` tell the Arduino to turn pin 13 on.
> 
> #### digitalRead(pin)
> Digital input pins can be read using the `digitalRead()` function.
> `digitalRead(13)` reads whether pin 13 is `HIGH` or `LOW`.

### Delays
> [!TIP]
> #### delay(ms)
> Programs can be temporarily stopped using the `delay()` function.
> `delay(250)` will stop the program for 250ms or one quarter-second.

## Resistors
Resistors use bands to show resistance. Each color corresponds to a number:
|color|number|
|-|-|
|Black|0|
|Brown|1|
|Red|2|
|Orange|3|
|Yellow|4|
|Green|5|
|Blue|6|
|Purple|7|
|Grey|8|
|White|9|

The first band is the first digit, the second band is the second digit, in a five-band resistor the third band is the third digit.

The second-last band is the multiplier (&times;10 ^ value).

The last band denotes tolerance:
|color|tolerance|
|-|-|
|brown|&plusmn; 1%|
|red|&plusmn; 2%|
|gold|&plusmn; 5%|
|silver|&plusmn; 10%|

> [!TIP]
> Resistors are not polarized. You can place them in any direction.

# Week 3

# Week 4
Week 4 is all about sound!

To create sound, we can fake analog output again with pulse width modulation. However, instead of changing the duty-cycle to fake less voltage, we'll change the period to fake frequency!

> [!TIP]
> #### tone(pin, frequency, duration)
> We can play audio tones using the `tone()` function.
> `tone(9, 440, 500)` tells the Arduino to play a 440 hz tone on pin 9 for 500 ms.
>
> #### noTone()
> We can stop audio tones using the `noTone()` function.
> `noTone()` tells the Arduino to stop playing a tone, if one is playing.

But the Arduino can't make noise by itself..

## Introducing the piezo!
A piezo (or piezoelectric speaker) uses the piezoelectric effect to create audible tones. Some piezos are polarized, but not all. Piezos can also be used in reverse, to detect sound/vibration rather than produce it.

# Week 5
## Delays and `millis()`
So far, we've been using `delay()` to control time. However, this pauses execution, which isn't always what we want. We can use a different function `millis()` to get the time since the program began without stopping execution.

> [!WARNING]
> `millis()` will overflow back to zero after about 50 days.

## New Part: Tilt Sensor
Tilt switches help determine the orientation of something. Accelerometers are a type of tilt sensor that gives out much more information. If you just want to know if something is up or down, a tilt switch works great!

# Week 6

# Week 7

# Week 8

# Week 9

# Week 10

# Week 11

# Week 12

# Week 13

# Week 14

# Week 15