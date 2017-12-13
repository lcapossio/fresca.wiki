# Welcome to the *fresca* project!  

[ ![License: GPL-3.0](https://img.shields.io/badge/license-GPL--3.0-red.svg) ](https://www.gnu.org/licenses/gpl-3.0)


This project aims to develop a temperature controller for beer fermenters (8 or more). The controller is based on an 
Arduino and the DS18B20 digital temperature sensor.
 It supports setting temperature operating point with hystheresis via an LCD Keypad shield, and support temperature 
display with additional 7-segment displays for each sensor. The controller will open valves (with relays) carrying 
cold liquid (water) that will run inside the fermenter through a serpentine coil thus cooling the beer.
 The controller also has control for a heating element in case of places with ver low ambient temperature.

Project parts:  

* *Arduino Mega 2560* or similar (depending on how many fermenters are needed)  
* LCD keypad shield (1)  
* *DS18B20* digital temperature sensor with OneWire interface (as many as needed)  
* *DHT22*  digital temperature/humidity sensor (as many as needed)  
* 7-segment displays (as many as needed)  
* 5v Relays (as many as needed)  

All the parts are readily-available arduino parts, so there should be no trouble getting them.  

*NOTE: Although this project was first started to aid in beer fermentation, it can be used in any temperature control 
project that has similar specifications.*