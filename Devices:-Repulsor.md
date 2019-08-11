![Repulsor](https://github.com/MatLomax/WireMod/blob/master/Images/Repulsor.png?raw=true)

Repels Players/NPCs away from the device.

## Pins

|I/O|Num|Type|Name|
|--|--|--|--|
|In|0|bool|Armed|
|In|1|int|Velocity|
|In|2|int|Distance|

## Settings

**TargetType**

|Value|Description|
|--|--|
|Players|Repels players|
|NPCs|Repels NPCs|
|All|Both of the above|

## Notes

**CAUTION:** A velocity of around `10` is 'sensible', while `100` will catapult you across the map.