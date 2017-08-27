# DISCLAIMER
CO2 is a dangerous gas.  It is odorless, invisible, and displaces oxygen.  This means you can't see it, you can't smell it, and it can easily make you take a forever nap.  If you're not comfortable with this gas or don't understand the safety precautions required... DON'T USE IT.  I make no claims on the safety of the system you build or on the ability of this code to properly alert you of a dangerous environment.  You use everything you find here **AT YOUR OWN RISK.**

# CO2 Subsystem Description
The CO2 system is used to dose plants with CO2 should concentrations fall below desired levels.  For reference, an average estimate of natural CO2 levels is 400 parts per million [ppm].  This subsystem is likely overkill for most growers since it takes quite a few plants (in an enclosed space) to drop CO2 levels enough to slow plant growth.  With that said, CO2 can be used to speed up plant growth or to supplement low light levels in some cases.

The below diagram should help you understand the main Components of the CO2 System and give you a good idea of how you'd like to attack your personalized project.

![CO2 Flow Diagram](https://github.com/cbrum11/automated-hydroponics/blob/master/IMG/CO2_Diagram.PNG?raw=true)

## System Architecture Overview
The CO2 control sub-system consists of A Wemos micro-controller which reads values from a K30 CO2 sensor.  In order to make sure an accurate reading is taken, the Wemos records 3 sequential readings from the sensor and compares their differences.  If all 3 reading differences are within a certain threshold, it is assumed the reading is accurate.  This guards against the system responding to an inaccurate sensor reading.  It also protects the system from acting during a CO2 event (such as when CO2 is released and the concentration is climbing rapidly).

Once an accurate reading is found, the CO2 is considered either **LOW, HIGH,** or **IN RANGE**.  The value of the reading along with the corresponding text is sent via MQTT to the Raspberry Pi and displayed on the monitor.  

* A **LOW** reading triggers the Wemos to activate the solenoid, thus releasing CO2 for a predetermined amount of time. 
* A **HIGH** reading triggers the Wemos to activate the CO2 Buzzer
* An **IN RANGE** reading triggers the Wemos to simply take 3 more CO2 readings and keep measuring

![CO2 Schematic](https://github.com/cbrum11/automated-hydroponics/blob/master/IMG/Schematics/CO2%20Subsystem%20Sch.png?raw=true)

