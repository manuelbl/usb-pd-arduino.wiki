The STM32 G4 family is a modern and powerful MCU family. Many chips include a dedicated USB PD peripheral (called *UCPD*) and thus require no additional hardware.


# Supported MCUs / Boards

- Nucleo-G431KB
- Nucleo-G4474RE


# Required Additional Components

No additional components needed.


# Pin Assignment


STM32 Pin | Board Label | Signal | Monitor | Sink | Peripheral
:-- |:-- |:-- |:--:|:--:|:--
PB6 | A6 | CC1 | X | X | UCPD, CC1
PB4 | A4 | CC2 | X | X | UCPD, CC2


# Exclusive Use of Peripherals

The below peripherals are used exclusively by this USB PD library. They cannot be used – directly or indirectly – by other code without interfering with the library operation.

As the only ADC is used by the library, `analogRead()` is no longer available.

Furthermore, SPI1 is not available if the library is run in power sink mode. If SPI communication is needed, use another SPI peripheral and its associated pins.


Peripheral | Monitor | Sink | Usage
:-- |:--:|:--:|:--
TIM7 | X | X | Timer for scheduling tasks
UCPD | X | X | USB PD peripheral
DMA1, channel 1 | X | X | Message reception
DMA1, channel 2 | X |   | Message transmission
