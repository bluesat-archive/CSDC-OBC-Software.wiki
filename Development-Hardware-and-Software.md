Hardware/Software List
----

##### Hardware

* TrxEB
* Arduino Due
* Atmel SAM-ICE

##### Software

* Atmel Studio
* Saleae Logic
* Smart RF Studio

Guides
----

### To connect the CC1120 to the OBC via the TrxEB

_See chapter 7 of the TrxEB User Guide._

* Disable the MCUs onboard the TrxEB by switching S2 to 'Disable'.
* Short the MCU pins (1 & 2) on header P4
* Connect SPI pins on the breakout header

The easiest way to test if the board is connected is to see how the MISO line responds to the MOSI line from the OBC when the CC1120 board is mounted and dismounted.

_not sure about this, need to test this first._


