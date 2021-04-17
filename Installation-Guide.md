This page provides instructions for how to correctly install the DrumPi application.

## Prerequisites

In order for the DrumPi program to function correctly, the following prerequisites must first be installed on the Raspberry Pi:
- git
- cmake
- libboost-test-dev
- libjack-jackd2-dev

To install these prerequisites, run the following in a terminal:
```
sudo apt install git cmake libboost-test-dev libjack-jackd2-dev
```

## Groups

Add your current user to the input, audio and spi groups by running the following in a terminal:
```
sudo adduser $(whoami) input
sudo adduser $(whoami) audio
sudo adduser $(whoami) spi
```
Reboot your system before continuing.   

## Enable SPI Interface

To enable the SPI interface, run the following in a terminal:
```
sudo raspi-config
```
Navigate to Interface Options -> SPI.   
Enable SPI interface.   

## Installing DrumPi

Once the above steps have been completed, the DrumPi program can be downloaded and built by running the following in a terminal:
```
git clone https://github.com/Quickeman/DrumPi.git
cd DrumPi
./install
```

The DrumPi program is now set up and installed on your machine. Happy drumming!

## Unit Tests

To run the suite of unit tests, run:
```
./run_tests
```
from the terminal.

See the [User Manual](https://github.com/Quickeman/DrumPi/wiki/User-Manual) for instructions on how to use the DrumPi.
