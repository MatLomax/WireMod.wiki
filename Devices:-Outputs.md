# Output Lamp

![Output Lamp](https://github.com/MatLomax/WireMod/blob/master/Images/OutputLamp.png?raw=true)

|I/O|Num|Type|
|--|--|--|
|In|0|bool|

Changes sprite based on the input value.

NOTE: Although this is called a lamp, it produces no light.

![Sprites](https://github.com/MatLomax/WireMod/blob/master/Images/Wiki/OutputLampExample.png?raw=true)

# Flip/Flop

![Flip/Flop](https://github.com/MatLomax/WireMod/blob/master/Images/FlipFlop.png?raw=true)

|I/O|Num|Type|
|--|--|--|
|In|0|bool|
|Out|0|bool|

Toggles a stored boolean value when the input toggles.

## Settings

**Trigger**

|Value|Description|
|--|--|
|Exit Only|Trips a wire when the value changes from `True` to `False`|
|Enter Only|Trips a wire when the value changes from `False` to `True`|
|**Enter and Exit**|Both of the above|

## Interaction

This device is the key to interacting with the vanilla wiring system. The device's function is perfectly suited to convert between WireMod's 'constant value' system and the vanilla 'electrical pulse' system.

See the [Automatic Door Example](https://github.com/MatLomax/WireMod/wiki/Examples) for a simple use case.