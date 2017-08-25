## An Effort Towards an Automated Hydroponic System

This page functions as a general overview of the system.  It should be used for general information and navigation purposes.  Visit the [[ How To Build | How To Build]] page for step by step instructions on how to implement the system.
___
## General Overview

This system was created for a senior project in mechanical engineering.  Three seperate Wemos (ESP8266) micro-controllers communicate via MQTT to a Mosquitto broker running on a Raspberry Pi.  Node-Red is used on the Pi to create a quick/efficient wireless user interface.

The system can really be viewed as 3 separate projects.

1. A way to measure and dose CO2
2. A way to measure EC and PH and dose both
3. A way to monitor the water level of a sump tank

The control portion of the system has been completed and works well.  Documentation is in progress and all improvements are welcome.

## Hardware Requirements and Responsibilities

Three seperate Wemos/ESP8266 micro-controllers are responsible for the following:

1. [[CO2 Measurement and Control | CO2 System]]
2. PH/EC Measurement and Control (Dosing Pumps)
3. Sump Tank Water Level (Broken-Finger Switches)

Additional items required for each subsystem are described below.

### CO2 Measurment and Control

Components
1. A K30 CO2 sensor | https://www.co2meter.com/products/k-30-co2-sensor-module
2. A 5V relay | https://www.amazon.com/gp/product/B01ICYMF08/ref=oh_aui_detailpage_o01_s00?ie=UTF8&psc=1
3. A 12V solenoid | *NEED TO ADD LINK*
4. Safety Buzzer | *NEED TO ADD LINK*

### PH/EC Measurment and Control (Dosing Pumps)

Components
1. Atlas Scientific EC probe/circuit | https://www.atlas-scientific.com/conductivity.html
3. Atlas Scientific ELECTRICAL ISOLATOR | https://www.atlas-scientific.com/product_pages/circuits/pwr-iso.html
2. Atlas Scientific PH probe/circuit | https://www.atlas-scientific.com/ph.html
3. Three Perisaltic Pumps | https://www.amazon.com/Homecube-Peristaltic-Miniature-Aquarium-Analytical/dp/B0196LDFJQ/ref=sr_1_sc_1?ie=UTF8&qid=1491888964&sr=8-1-spell&keywords=perisaltic+pump
4.  Nutrient solutions and PH solutions

### Sump Tank Water Level

Components
1. Three Broken Finger Switches | https://www.amazon.com/URBEST-Controller-Vertical-Floating-Pressure/dp/B01LX627TC/ref=sr_1_7?ie=UTF8&qid=1491889220&sr=8-7&keywords=arduino+water+level
2. A sump tank of your chosing.

***WORK IN PROGRESS***
