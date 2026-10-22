# Intro

This project started as a fork of https://github.com/rixvet/IntergasBoilerReader adapted to work with my *Intergas Kombi Kompakt HRE 36/30 A* boiler, but it quickly grew up to a state where most of the code is new. 

Features:
- Reads and displays in the console most of the known data available for the HRE boiler (state, extra state and runtime stats commands).
- Reads the boiler settings (temperature settings, comfort mode and installer parameters) at startup and every 15 minutes. It never writes them.
- The most relevant data is published to an MQTT broker as sensors bundled in a boiler device that is auto-discovered by Home Assistant.
- Much improved error handling, data logging and reconnection logic.

![Home Assistant device for the boiler](https://raw.githubusercontent.com/oscahie/IntergasHREBoilerReader/trunk/home_assistant.png)

# Dependencies
```
pip3 install pyserial paho-mqtt
```
Note: Requires Python 3.9 or later.

# Connection to the boiler

You'll need a FTDI USB to TTL serial device that **ensures galvanic isolation** (e.g. I purchased [this one](https://www.amazon.nl/dp/B07L2VLY5D?smid=A3U321I9X7C9XA&ref_=chk_typ_imgToDp&th=1) and wire it to the boiler's X5 connector (using an ATX 4 pin plug like [this one](https://es.aliexpress.com/item/1005006821754564.html?)) following this schema:

FTDI TTL | X5 Interface
---------|-------------
RX       | TXD
TX       | RXD
GND      | GND

You need to cross RX/TX from FTDI TTL to X5 interface. Set the VCC jumper to 5v. You don't need to connect the VCC wire from the X5 interface..

# Usage

I run this on a Raspberry Pi 2B permanently mounted near the Intergas boiler.

Edit the MQTT details, host, port and client ID in the python script, and preferably create a new dedicated user in HA for this. Then find out the associated serial port for the USB device and run it, e.g.:

`python3 intergas_hre.py --mqtt-user <user> --mqtt-password <password> --port /dev/ttyUSB0`

For 24x7 runnning and launching automatically after booting I created a new `systemd` service and rely on `screen` to handle persistent sessions that I can attach to if needed.

`/etc/systemd/system/intergas-boiler.service`

```
[Unit]
Description=Intergas HRE Boiler Monitoring
After=network.target

[Service]
User=pi
WorkingDirectory=/home/pi/IntergasHREBoilerReader
Type=simple
ExecStart=/usr/bin/screen -DmS boiler /usr/bin/python3 /home/pi/IntergasHREBoilerReader/intergas_hre.py --mqtt-user <user> --mqtt-password <password> --port /dev/ttyUSB0
ExecStop=/usr/bin/screen -S boiler -X quit
Restart=on-failure
RestartSec=10

[Install]
WantedBy=multi-user.target
```
