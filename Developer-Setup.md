Thanks to [PlatformIO](http://platformio.org/) it is very easy to develop for KBox on Windows, Linux, Mac OS.

# Installation

## Installing PlatformIO

The general steps are the same for all platforms:

 - Make sure you have python 2.7 installed and that it is in your system path. If you open a terminal (or command line in Windows) and type `python -v`, you should see something like this:

        $ python --version
        Python 2.7.11

 - Update the python package manager `pip`

        $ pip install -U pip

    (On Linux you might need to use `sudo`)

 - Install PlatformIO via pip

        $ pip install -U platformio

    (On Linux you might need to use `sudo`)

 - Make sure PlatformIO is working

        $ platformio --version
        PlatformIO, version 2.9.1

## Installing Atom

If you do not already have a favorite IDE, you can use [Atom](https://atom.io). It's a free and very capable solution!

 - Get Atom for your platform from https://atom.io/.
 - When the installation is done, open the Settings page (click on the cog igon in the left-most bar)
 - Open the "Install" pane to install packages
 - Type "platformio" in the search box and install `platformio-ide`
 - Restart Atom after the installation and open the project
 - Watch the "Getting started with Atom" video on the [Atom documentation](https://atom.io/docs) page

# Usage

## Building KBox firmware

To build KBox firmware, run:

    $ platformio run -e host

To upload KBox firmware, first make sure you are connected via USB and then run: 

    $ platformio run -e host -t upload

Most of the time, this command will be able to automatically re-program KBox firmware but in some cases, you might be asked to press the "RESET" or "PROGRAM" button. It is the button in the bottom left of the board.

## Building and flashing the KBox WiFi firmware

The WiFi chip is a separate micro-controller and has it's own program. The source code for the WiFi chip is in the `src/esp` folder of the project.

To build the WiFi firmware, run: 

    $ platformio run -e esp

To flash the WiFi firmware, you must first flash a special program in the main micro-controller. That program will allow you to upload the WiFi firmware.

To build and upload the special firmware:

    $ platformio run -e program-esp -t upload

> When you upload the special firmware upload image, the led on the top right corner will be green to show that the board is ready to receive the WiFi firmware. The "running light" led on the bottom left corner will blink when data is sent or received.

To upload the WiFi firmware:

    $ platformio run -e esp -t upload

> Note: There is a known bug which prevents this from working at the moment. See [issue #2](/sarfata/kbox-firmware/issues/2) for a work-around until we fix this.

## Using Atom to build and flash

If you are using Atom, you can choose which program you want to work on (the main firmware `host`, the wifi firmware `esp` or the special firmware to upload the wifi firmware `program-esp`) via the selector at the bottom of the screen:

![PlatformIO environment selector in Atom](http://i.imgur.com/gVrb0fI.png)

Just follow the instructions above, and select a similar command. For example, to flash the main firmware, you need to choose the Upload option with environment equal to "host":

![PlatformIO selecting Upload for environment host](http://i.imgur.com/V6hr4FX.png)
