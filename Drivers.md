Contents
----

### Drivers Folder

The Drivers are located in `src > Drivers`

### Drivers' Note

Drivers will be split into two categories:

1. Low level drivers written by Atmel/Other Chip manufacturers.
  * The low level drivers should keep the same folder/code structure as provided by Atmel
2. High(er) level drivers written by us for BLUEsat boards
  * The BLUEsat drivers will be things written by us used to control the boards and low-level things not currently handled easily by the Atmel drivers. Examples include:
    * DebugWrite (through UART)
    * TransmitStringToEarth (*char outputBuff)
    * ReadCommandFromEarth (*char inputBuff)
    * SetAttitude(int angle1, int angle2, int angle3)