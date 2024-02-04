Welcome to USB PD Wiki!

Find all the information for creating your own USB Power Delivery application using simple Arduino code, e.g. about creating a [USB PD Protocol Analyzer for 5 USD](USB-PD-Protocol-Analyzer-for-5-USD), or setting up a [PlatformIO project](PlatformIO-Project).


## Modes of Operation

**Monitor Mode**: The library monitors the USB PD communication between two devices but does not interact. In monitor mode, less additional hardware, less wiring and less pins are used. Many Wiki pages explicitly highlight the difference between *Monitor* and *Sink* mode.

**Power Sink Mode** / **Sink Mode**: The library acts as a power sink and interacts with a power supply (aka power source) using USB PD messages. Sink mode requires more hardware components and more pins. Many Wiki pages explicitly highlight the difference between *Monitor* and *Sink* mode.


## Board-specific Information

- [STM32 F1 Family](STM32-F1-Family)
- [STM32 F4 Family](STM32-F4-Family)
- [STM32 G0 Family](STM32-G0-Family)
- [STM32 G4 Family](STM32-G4-Family)
- [STM32 L4 Family](STM32-L4-Family)
- [X-NUCLEO-SNK1M1](X-NUCLEO-SNK1M1)


## Additional Components

Some MCUs require additional components:

- [Schematic](Schematic)
- [Proto Board for Monitor Mode](Proto-Board-for-Monitor-Mode)
- [Proto Board for Sink Mode](Proto-Board-for-Sink-Mode)
