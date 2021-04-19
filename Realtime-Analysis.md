## Keyboard Input

## Display

The display updates with a fixed refresh rate of 30Hz, which is a standard for video displays. This gives a maximum latency between actions and visible display updates of 33ms.

The Raspberry Pi communicates with the Max7219 chip via the SPI bus. Using the WiringPi library, a baud rate of 32000000 baud is used. Each flush() call sends 16 bytes via the SPI bus, giving 128 bits per refresh. At the given baud rate, the transmission time required is 4us.

## Audio
