# Description
_Using Audio VU Meters to visualize CPU and Network usage of your Raspberry Pi._

Webinterfaces to monitor your RPi are neat and useful, but what if you want to have an analog display that physically shows you what your RPi is doing? 

There are many explanations out there that show how to use a small LCD Display to monitor your Raspberry Pi, but I haven't found any about using a VU meter.

This project is especially useful for people who salvage old HiFi equipment to create a casing for a Raspberry Pi. Use the old fashioned VU meters to give your raspberry pi a more hipster look :)

# Components & Tools
- Raspberry Pi 3 Model B+
- 2 VU Meter

    Any analog VU Meter will do. _Technically you can also use a voltmeter that is rated for 0 - 5V_
- Trimpots

    You should be able to adjust resistance between 0 and 20k Ohms. Maybe use more trimpots to get a finer adjustment range
- Multimeter
- Bench Power Supply

    ideally can support low voltages of less than 3 V. Best: can step up in 10mv increments
- Wires. You always need wires

## Optional Components

- MCP4299 DAC

    2 Channel, 12 bit, Digital to Analog Converter
- MCP4725 DAC

    1 Channel, 12 bit, Digital to Analog Converter
- Capacitors

    10µF and 100nF Capacitors