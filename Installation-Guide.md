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
Navigate to `Interface Options` -> `SPI`, and choose `<Yes>`.


## Set To Console Boot

<b>Note:</b> this step is optional but <b>highly recommended</b> for optimal performance.

Still in the `raspi-config` menu, navigate to `System Options` -> `Boot / Auto Login`, and select `Console Autologin`.

Close the `raspi-config` menu by selecting `<Finish>`.


## Installing DrumPi

Once the above steps have been completed, the DrumPi program can be downloaded and built by running the following in a terminal:
```
git clone https://github.com/Quickeman/DrumPi.git
cd DrumPi
./install
```

The DrumPi program is now set up and installed on your machine. Happy drumming!

See the [User Manual](https://github.com/Quickeman/DrumPi/wiki/User-Manual) for instructions on how to use the DrumPi.


## Unit Tests

To run the suite of unit tests, enter:
```
./run_tests
```


## Setting Up Headless Boot

If you want to run the DrumPi headless, i.e. without a computer monitor connected, there are a few steps you'll need to take.

1. Complete the installation instructions above for the `pi` user, making sure to complete the "Set To Console Boot" step.

2. Open the `.bashrc` file by entering:
```
nano ~/.bashrc
```

3. Add the following to the end of the file:
```
cd ~/DrumPi
./DrumPi
```
<b>Note:</b> if your DrumPi directory is not in the home (`~`) directory, you'll need to enter the actual path in the `cd` command. For example, `cd ~/apps/DrumPi`.

4. Save the file and close the text editor by pressing `Ctrl-X`, `Y` and then `Enter`.

When booting up, the Pi will now boot up into the DrumPi program.

<b>Note:</b> You must have a USB computer keyboard and USB audio interface/sound card connected when the Pi is powered on, or DrumPi will not start correctly.

Should the DrumPi program exit (or fail to open) and you want to restart it without rebooting the Pi, enter: 
```
./DrumPi
```
