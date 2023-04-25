The additional hardware required for several MCUs can easily be implemented on a proto board. The below proto board implements the [schematic](Schematic) and adds connectors and headers.



<img src="https://github.com/manuelbl/usb-pd-arduino/wiki/images/Monitor%20Top%20Side.svg" alt="USB PD Monitor Proto Board Top Side">

<img src="https://github.com/manuelbl/usb-pd-arduino/wiki/images/Monitor%20Bottom%20Side.svg" alt="USB PD Monitor Proto Board Bottom Side">

To monitor the USB PD communication, an intermediate plug needs to be connected between the two USB PD devices. The below USB C adaptor board with both a male and a female USB C connector works.

<img src="https://github.com/manuelbl/usb-pd-arduino/wiki/images/USB%20C%20Intermediate%20Plug.jpeg" alt="USB C Intermediate Plug" height="300">

<img src="https://github.com/manuelbl/usb-pd-arduino/wiki/images/Monitor%20Proto%20Board.jpeg" alt="Monitor Proto Board" height="300">


Note that the relevant signals are called **A5** (for CC1) and **B5** (for CC2). *GND* must also be connected to the proto board. 

<img src="https://github.com/manuelbl/usb-pd-arduino/wiki/images/Monitor%20Proto%20Board%20With%20Adapter.jpeg" alt="Monitor Proto Board with Adapter" height="500">

## Bill of Materials (BOM)

Label | Component | Quantity
:-- | :-- | --:
LM393P | Dual comparator with open-collector output | 1
1K | 1kΩ resistor | 1
3.3K | 3.3kΩ resistor | 2
– | 6 pin header | 1
– | 3 pin header | 1
– | USB C intermediate adaptor board | 1
