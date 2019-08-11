![AutoDoorAnimated](https://user-images.githubusercontent.com/1562860/62822671-931dfc00-bb7e-11e9-97c0-0cbd09cba842.gif)

## Parts
* 1x [Player Distance Sensor](https://github.com/MatLomax/WireMod/wiki/Devices:-Sensors#player-distance-sensor)
* 1x [Constant Integer](https://github.com/MatLomax/WireMod/wiki/Devices:-Inputs#integer-constant)
* 1x [Less Than Comparison](https://github.com/MatLomax/WireMod/wiki/Devices:-Comparison#less-than)
* 1x [Flip/Flop Output](https://github.com/MatLomax/WireMod/wiki/Devices:-Flip-Flop)

## Connections
* Player Distance Sensor (PinOut0) <=> Less Than (PinIn0)
* Constant Integer (PinOut0) <=> Less Than (PinIn1)
* Less Than (PinOut0) <=> Flip/Flop (PinIn0)
* Flip/Flop (PinOut1) <=> Door (USING VANILLA WIRE)

![AutoDoor](https://user-images.githubusercontent.com/1562860/62822662-77b2f100-bb7e-11e9-986e-1264f51e61e1.png)

## Notes

The Player Distance Sensor can easily be replaced by or combined with an NPC Distance Sensor.

Works equally well with actuated blocks.

You can also add a Team Color Constant and connect it to the Player Distance Sensor to only open the door to players on a given team.