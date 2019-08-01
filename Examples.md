## Automatic door

### Parts
* 1x Player Distance Sensor
* 1x Constant Integer
* 1x Less Than Comparison
* 1x Flip/Flip Output

### Connections
* Player Distance Sensor (PinOut0) <=> Less Than (PinIn0)
* Constant Integer (PinOut0) <=> Less Than (PinIn1)
* Less Than (PinOut0) <=> Flip/Flop (PinIn0)
* Flip/Flop (PinOut1) <=> Door (USING VANILLA WIRE)

