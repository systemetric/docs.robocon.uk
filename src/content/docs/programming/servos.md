---
title: Servos
category: Programming
sidebar:
  order: 5
---
Servos are a bit like motors, except their position is fixed. This is useful for building an arm mechanism that grabs cubes, or anything else that has fixed states that it needs to be in.

Similarly to motors, the position of a servo is expressed as a percentage. This can be negative.

Servos are plugged into the **Servo** ports on the BrainBox. The numbers present on each port correspond to the index used in your code.

Most servo ports can also be used as GPIO, see [this page](/programming/gpio) for information on using GPIO.

## Python

Servo control is provided by the `IO` class in the `robocon.brain` submodule. You will need to import `IO` and the `PWM_SERVO` constant from this module before using servos.

You can control servos using the `servos` property of the `IO` object. To set the servo 0 to the 50% position use:

```python
I.servos[0].mode = PWM_SERVO
I.servos[0] = 50
```

:::tip
For example, to control servo 3 instead, replace `servos[0]` with `servos[3]`. Again, remember that indexes start at 0. On generation 2 BrainBoxes servos are numbered 1-4 instead.
:::

:::note
Servo positions are weird, 0% refers to a "neutral" position that is typically the centre of movement. 100%/-100% may also not correspond to the start/end positions of the servo respectively, for this reason, you can set the position beyond 100%/-100%, though setting too far may damage your servos! On generation 3 BrainBoxes the position is limited between -140% and 140%.
:::

Here's a more complete example, moving servo 0 between two positions:

```python
from robocon.brain import *
import time

I = IO()
I.servos[0].mode = PWM_SERVO

while True:
    # set servo 0 to the 50% position
    I.servos[0] = 50

    # wait for the servo to finish moving
    time.sleep(1)

    # set servo 0 to the -100% position
    I.servos[0] = -100

    time.sleep(1)
```

:::tip
Add a delay with `time.sleep` to wait for the servos to finish moving into their new positions.
:::

## Blockly

Blocks for controlling servos can be found in the **Movement** section.

## Setting initial servo position

The initial position of servos can be set before your code starts running using project attributes.

|Attribute||
|-|-|
|`servo0_pos`|Initial position of servo 0|
|`servo1_pos`|Initial position of servo 1|
|`servo2_pos`|Initial position of servo 2|
|`servo3_pos`|Initial position of servo 3|
