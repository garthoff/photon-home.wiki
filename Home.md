#Welcome to the photon-home wiki!
## Overview
This wiki will describe an OpenHAB domotica setup which makes use of several Photon Wifi microprocessor boards.
Connected to the Photons are sensors and other hardware. 

## OpenHAB
version 1.7.x

## Hardware

### Raspberry Pi (version B)

### Particle Photon

### Sensors and peripheral

#### LDR (Light measuring)
Many of the Photons have an LDR sensor to measure and log the light situation in the room.
We need a 10 kOhm resistor between de LDR and de GND.

#### RGB LED strip (color LED light)
A 12V RGB LED strip is connected to a Photon which can be controlled over the internet.

#### PIR (motion detection)
Several Photons have a PIR attached to sense motion. Upon motion it is possible to e.g. turn on a LED strip or send an alert.

#### DS18S20 (Temperature)
Many of the Photons have a temperature sensor to measure and log the temperature in the room.

#### IR LED Receiver ()
To send a command to the system an IR LED receiver can be added. 

#### IR LED Transmitter ()
T.B.D

#### DHTxx
T.B.D

#### BMP180 
T.B.D

