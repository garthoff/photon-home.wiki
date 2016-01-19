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
It is possible to control the color of the light of the strip.
It is possible to turn LED on/off and to control (dim) the light brightness. 

#### White LED strip (white LED light)
A 12V LED strip is connected to a Photon which can be controlled over the internet.
It is possible to turn LED on/off and to control (dim) the light brightness.

**External links:**
http://iot-playground.com/esp8266-led-dimmer

#### PIR (motion detection)
Several Photons have a PIR attached to sense motion. Upon motion it is possible to e.g. turn on a LED strip or send an alert.

**External links:**
http://iot-playground.com/esp8266-wifi-pir-motion-sensor

#### DS18S20 (Temperature)
Many of the Photons have a temperature sensor to measure and log the temperature in the room.

**External links:**
http://iot-playground.com/esp8266-wifi-ds18b20-temperature-sensor

#### IR LED Receiver (TSOP-????)
To send a command to the system an IR LED receiver can be added. 

#### IR LED Transmitter ()
To transmit a command via IR e.g. to turn off the TV.

#### DHT22 (Temperature and humidity sensor)
T.B.D

#### BMP180 (Barometer, Temperature)
To measure the air pressure and temperature e.g. to forecast the weather.

**External links:**
http://iot-playground.com/esp8266-air-pressure-and-weather-forecast-sensor

#### DoorContact Sensor (MC-38)
Sensor to check whether a door/window is open or closed.

**External links:**
http://iot-playground.com/nrf24l01-low-power-door-window-sensor

#### DoorBell (two wires)
T.B.D


#### Relay switch #### 
Relay to switch 220/230V current.

**External links:**
http://iot-playground.com/esp8266-relay-switch