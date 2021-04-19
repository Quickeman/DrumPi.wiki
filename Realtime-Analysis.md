### Keyboard Input

A USB keyboard will have inherent latency. This is due to a combination of characteristics, including key travel distance, matrix scan rate, USB transmission, and debounce algorithms. Without access to an oscilloscope (due to the working from home), this latency could not be quantitatively measured. However the total latency introduced by the keyboard itself is assumed to be small, as keyboards are designed/expected to respond immediately with minimal delay.

One parameter that could be measured was the time taken for a callback to occur when an event is detected by the program. If this delay is large, near-simultaneous events could be missed or lead to the second event being processed much later than the first. The time taken from when an event was first detected to when the callback returned after the keypress had been processed was measured. This was observed to take on average 7us, with a maximum delay of 21us. Hence the latency introduced by the processing of the keyboard event is negligible.

### Display

The display updates with a fixed refresh rate of 30Hz, which is a standard for video displays. This gives a maximum latency between actions and visible display updates of 33ms.

The Raspberry Pi communicates with the Max7219 chip via the SPI bus. Using the WiringPi library, a baud rate of 32000000 baud is used. Each flush() call sends 16 bytes via the SPI bus, giving 128 bits per refresh. At the given baud rate, the transmission time required is 4us.

Since the project was developed outwith lab, no test equipment such as oscilloscopes or logic analysers were available to attain more accurate real-time analysis figures.

### Audio
