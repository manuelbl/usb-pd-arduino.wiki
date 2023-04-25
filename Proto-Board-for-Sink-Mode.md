The additional hardware required for several MCUs can easily be implemented on a proto board. The below proto board implements the [schematic](Schematic) and adds connectors and headers.


<img src="https://github.com/manuelbl/usb-pd-arduino/wiki/images/Sink%20Top%20Side.svg" alt="USB PD Sink Proto Board Top Side">

<img src="https://github.com/manuelbl/usb-pd-arduino/wiki/images/Sink%20Bottom%20Side.svg" alt="USB PD Sink Proto Board Bottom Side">

The above design uses a USB C breakout board with a USB C receptacle (female). The proto board connects all 4 GND and all 4 VCC pins. Many other options exist.

Additionally, it uses screw terminals to connect the consumer to the power provided by the USB power supply. 

<img src="https://github.com/manuelbl/usb-pd-arduino/wiki/images/Sink%20Proto%20Board.jpeg" alt="Sink Proto Board" height="400">


## Bill of Materials (BOM)

Label | Component | Quantity
:-- | :-- | --:
LM393P | Dual comparator with open-collector output | 1
100 | 100Ω resistor | 2
200 | 200Ω resistor | 2
1K | 1kΩ resistor | 1
3.3K | 3.3kΩ resistor | 2
5.1K | 5.1kΩ resistor | 2
– | 10 pin header | 1
– | 2 pin screw terminal | 1
– | USB C receptacle | 1
