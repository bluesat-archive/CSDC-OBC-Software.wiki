Driver details
----

There is a dedicated 6 pin block on the Arduino Due for SPI, see the schematic for details.

### Slave Enable Pins
There are 4 slave enable pins available. We currently use two.

| \#define     | SAM3X I/O Line | Arduino Pin | Used for |
|:--------    |:--------       |:--------    |:-------- |
|SPI_DEVICE_0 | PA28           | 10          | *nothing yet* |
|SPI_DEVICE_1 | PA29           | 4           | [CC1120](CC1120-Driver) |

### Chip Select Macro
There are 4 different chip selects available - allowing us to connect 4 devices directly to the enable pins. This macro was used allowing us to just use 0, 1, 2, or 3 to select our slave device. Use the defines SPI_DEVICE_0 ... etc since they are easier to read.
```c
#define spi_get_pcs(chip_sel_id) ((~(1u<<(chip_sel_id)))&0xF)
```
