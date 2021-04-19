## Keyboard Input

A USB keyboard will have inherent latency. This is due to a combination of characteristics, including key travel distance, matrix scan rate, USB transmission, and debounce algorithms. Without access to an oscilloscope (due to COVID-19 working from home), this latency could not be quantitatively measured. However the total latency introduced by the keyboard itself is assumed to be small, as keyboards are designed/expected to respond immediately with minimal delay.

One parameter that could be measured was the time taken for a callback to occur when an event is detected by the program. If this delay is large, near-simultaneous events could be missed or lead to the second event being processed much later than the first. The time taken from when an event was first detected to when the callback returned after the keypress had been processed was measured. This was observed to take on average 7us, with a maximum delay of 21us. Hence the latency introduced by the processing of the keyboard event is negligible.


## Display

The display updates with a fixed refresh rate of 30Hz, which is a standard for video displays. This gives a maximum latency between actions and visible display updates of 33ms.

The Raspberry Pi communicates with the Max7219 chip via the SPI bus. Using the WiringPi library, a baud rate of 32000000 baud is used. Each flush() call sends 16 bytes via the SPI bus, giving 128 bits per refresh. At the given baud rate, the transmission time required is 4us.

Since the project was developed outwith the lab, no test equipment (such as an oscilloscope or logic analyser) was available to attain more accurate real-time analysis figures.


## Audio

JACK – a system designed for real-time, low-latency audio – is used as the audio engine of the DrumPi, so the primary latency comes from the buffer-based system enforced by JACK.
JACK's backend uses ALSA, which splits up the output audio buffer into periods.
In the DrumPi, the buffer is split into 3 periods of 128 frames.

These figures allow for calculating a fairly precise latency to the audio stream.
The latency will be 2.5 ± 0.5 periods, or 320 ± 64 samples.
For the used sample rate of 48kHz, this translates to a time latency of 6.67ms ± 1.33ms – a maximum deviation of 20%.

The latency in a drum sound being heard can be attributed to this in addition to the keyboard interpreter's latency.
Of these, the buffer-induced latency is by far the dominant.

Trained musicians can hear as little as 10ms of latency in audio, so this figure is within acceptable bounds.

### USB vs. on-board audio

Using a USB audio interface, it is recommended to split the output buffer into three periods instead of two.
By testing different period sizes, 128 samples per period was determined to give the most reliable performance for the least latency.

With the Pi's on-board audio driver, the minimum buffer size is 2048 samples total, giving a latency of 42.7ms.
This would be very noticable, so using a USB interface is a must.
