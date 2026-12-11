# Installation and Setup

This page describes how to install and set up this project.

There are three main steps:

1. Installing Micropython
2. Installing the Python code.
3. Connecting to your Wi-Fi network.

## Installing MicroPython on your Pico-W

1. Download the latest stable build of [Pico W MicroPython](https://micropython.org/download/RPI_PICO_W/). 
   [This is the direct link](https://micropython.org/resources/firmware/RPI_PICO_W-20260824-v1.29.0.uf2).
   There may be a newer version available, so check the 
   [MicroPython download page](https://micropython.org/download/RPI_PICO_W/) for the latest version.
   Note also that Pico2-W is supported by this project, the Micropython firmware is different. 
2. Connect a micro-USB cable to your PC.  Hold down the white "BOOTSEL" button on the Pico-W, and insert the
   micro-USB cable into your Pico-W.
3. The Pico-W should appear as a USB storage device on your computer.  On mine, it shows up as "RPI-RP2 (F:)".
4. Copy/Paste the MicroPython .uf2 file to this drive.
5. Disconnect the Pico-W and prepare for the next step.

## Installing this software onto the Pico-W

The easiest way to get this software installed onto your Pico-W is to use the `loader.py` tool, also
provided in this repository.  

Note that these commands are written from a Windows perspective, but the Python commands should work the same way 
on macOS or Linux.  I have no Macs, so I cannot test this.

1. Download Python 3 from https://www.python.org/downloads/ and install it.  Make sure to select "Add 
   Python 3 to Path."
2. Download the contents of this GitHub repository as a zip.  Use
   [this URL](https://github.com/n1kdo/KPA500-remote/archive/refs/heads/master.zip)
3. Unpack that zip file somewhere. 
4. Open a command prompt.  (your choice.  Could be PowerShell, could be good old CMD.)
5. From the command line, execute the following command: `pip install pyserial` -- this will install the Python 
   serial port support.
6. Change directory to where you unpacked the GitHub zip file, and then change directory to the `src/loader` directory.
7. From the command line, execute the following command: `python loader.py` -- this will install all the python  
   software onto the Pico-W.

If you want to experiment, you can use the open-source "Thonny" IDE to load the python source code and HTML files
onto the Pico W.  Unfortunately, Thonny cannot load binary files, but you can work around this "upload" feature in
the "Files" page.

## Setup and Connecting to your Wi-Fi Network

The software has a setup web page that allows you to set the SSID and secret to connect to you Wi-Fi network, 
but how can you access this page if the controller is not already connected to your network? This is the function
of the "mode" button. When the mode button is held down at power up, the device will start as a Wi-Fi access point
named "kpa500" using password "elecraft".  Connect to this access point with your phone or other Wi-Fi device. Some 
devices will complain that this network does not offer Internet access--that is ok, because it does not! 
You may need to check a box to keep your device connected to this network.

Once connected to the "kpa500" network, open the device's web page by accessing http://192.168.4.1 – from here you
can click the "Setup" link and configure the network. After you enter your network’s SSID and secret, click the "Apply"
button to save the configuration, and then press the "Restart" button to return the device to normal mode.

Access point mode can also be used in locations where there is no Wi-Fi service, the device is completely 
usable in access point mode.

## Connections

| Connector | Type                    | Purpose                |
|-----------|-------------------------|------------------------|
| J1        | DE9P                    | KPA500 serial control  |
| J2        | DE9P                    | KAT500 serial control  |
| J3        | Coaxial Power Connector | 12 volts on center pin |

## Controls and Indicators

| Control/Indicator | Purpose          |
|-------------------|------------------|
| LED D2            | Status indicator |
| Switch SW1        | Mode Selector    |

The Status Indicator normally blinks out the device's IP address in slow Morse code.  
When the device is configured in Access Point mode, it will blink out "AP" followed by the device's IP address. 
If the device cannot connect to the Wi-Fi network, it will blink "ERR" in Morse code.

Hold down the Mode Selector button two seconds to switch the device in or out of Access Point Mode (for configuring
the Wi-Fi network.) The device will restart, and you should see a different message blinking out in Morse code.

## What is all this software stuff, anyway?

Here's a brief guide to what all code is...

### Application files:

This table describes what the source modules do.

| Filename                              | Description                                                                      |
|---------------------------------------|----------------------------------------------------------------------------------|
| src/kpa500-remote/http_server.py      | this is a lightweight HTTP ("web") server.                                       |
| src/kpa500-remote/kat500.py           | code to support KAT500.                                                          |
| src/kpa500-remote/kdevice.py          | code that provides commom support for both KAT500 and KPA500.                    |
| src/kpa500-remote/kpa500.py           | code to support KPA500.                                                          |
| src/kpa500-remote/main.py             | mainline program.                                                                |
| src/kpa500-remote/morse_code.py       | code to send morse code on the LED.  Not all letters are included to save space. |
| src/kpa500-remote/serialport.py       | cross-platform serial port abstraction, works on MicroPython and Python.         |
| src/kpa500-remote/utils.py            | common code                                                                      |
| src/kpa500-remote/content/favicon.ico | Icon for web site                                                                |
| src/kpa500-remote/content/files.html  | files page                                                                       |
| src/kpa500-remote/content/kat500.html | KAT 500 web interface page                                                       |
| src/kpa500-remote/content/kpa500.html | KPA 500 web interface page                                                       |
| src/kpa500-remote/content/setup.html  | setup page                                                                       |
| src/kpa500-remote/data/config.json    | configuration file for device.                                                   |

Note that it is possible to modify any of the User Interface pages.  The software wants to protect these files, you
will need to upload them using a different name, and then rename them.

If you feel adventurous, you can modify the `config.json` file to set your Wi-Fi SSID and secret prior to loading the
software.

### Additional Stuff

Here's the code that makes up the "Easy Loader".

| Filename              | Description                                                                       |
|-----------------------|-----------------------------------------------------------------------------------|
| src/loader/loader.py  | tool to more easily install Python code on Pico W                                 |
| src/loader/pyboard.py | code to allow communication and control of MicroPython boards, used by loader.py. |

### Development Diagnostics & etc.

The KAT500-Remote and KPA500-Remote network wire protocols have no public documentation, so I wrote some tools to help
me reverse engineer them. (I did start with [Wireshark](https://www.wireshark.org/)...)  These are included for 
completeness.

| Filename                              | Description                                                                     |
|---------------------------------------|---------------------------------------------------------------------------------|
| diagnasties/kat500-remote-client.py   | a tool I made to help reverse-engineer the KAT500 remote network wire protocol. |
| diagnasties/kat500-serial-listener.py | a tool I made to help reverse-engineer the KAT500 remote serial wire protocol.  |
| diagnasties/kpa500-remote-client.py   | a tool I made to help reverse-engineer the KPA500 remote network wire protocol. |
| diagnasties/kpa500-serial-listener.py | a tool I made to help reverse-engineer the KPA500 remote serial wire protocol.  |

n1kdo 20261211
