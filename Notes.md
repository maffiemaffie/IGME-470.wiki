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



# Week 5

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