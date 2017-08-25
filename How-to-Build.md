# Build Steps Overview

1. [Get your Raspberry Pi up and running](https://github.com/cbrum11/automated-hydroponics/wiki/How-to-Build#step-1--getting-the-raspberry-pi-up-and-running)
2. [Create and test an MQTT server on the Raspberry Pi (Mosquitto)](https://github.com/cbrum11/automated-hydroponics/wiki/How-to-Build#step-2--creating-and-testing-an-mqtt-server)
3. Get the Raspberry Pi to act as a Wifi Hotspot
4. Build and test Water level Monitoring system
5. Use Node-Red to build visual gauges
6. Build and test CO2 system
7. Use Node-Red to add more visual gauges
8. Build and test EC/PH system
9. Use Node-Red to add more visual gauges

# Build Step Walk-Through

## Step 1 | Getting the Raspberry Pi Up and Running

If your Raspberry Pi is new, you'll need to download an operating system in order to use it.  The easiest way to do this is through "NOOBS".  Visit [This Official Raspberry Page](https://www.raspberrypi.org/learning/software-guide/quickstart/) for instructions on how to properly get up and running.  Basically you'll download the OS to an SD card and then put it into your Raspberry Pi.  If given the choice, don't install some obscure operating system, stick with NOOBS and the current version of Raspbian.  

> Random fun fact of the day: the different versions of Raspbian are named after Toy Story characters.

Once you're up and cooking with Raspbian installed, you'll want to be able to download the other software programs we need.  To do this, you've got to be connected to the internet.  This can be accomplished by plugging an Ethernet cable into your Pi or by connecting to a currently available wireless network.

**Note:**  _The Raspberry Pi 3 comes with built in wireless capabilities.  If you have an earlier model Raspberry Pi, you'll need to buy a wireless dongle._

[This Internet Connection How To Page](https://www.raspberrypi.org/learning/software-guide/wifi/) should get you connected to the internet. A big kudos to the Raspberry Pi community for their awesome documentation.

**Note:** _If you have any trouble getting your Raspberry Pi up and running, [THIS TUTORIAL](http://lifehacker.com/the-always-up-to-date-guide-to-setting-up-your-raspberr-1781419054) is also an excellent step by step walk-through of the process._

Finally, it's always a good idea to make sure the rest of the software on the Raspberry Pi is up to date.  If you've never used Linux or a Raspberry Pi before, this might be a little confusing.  Most of the features of your Raspberry Pi are accessible via command line prompts (as opposed to icons and programs like a Windows or Mac system).  If you do not know how to use command line prompts visit [THIS PAGE](https://www.raspberrypi.org/documentation/usage/terminal/) for help.

Once you're clear on how to use the terminal, simply type the below command to update your Raspberry pi.

`sudo apt-get update`

Nice job.  Onward to Step 2!

## Step 2 | Creating and Testing an MQTT Server

So, most people have never heard of MQTT, but today's your lucky day, because it will change your life.  Basically, MQTT is a lightweight messaging protocol that allows all sorts of wireless devices to communicate effectively.  It's easy to learn and has available libraries for all the popular languages.  What's not to love?

Our Raspberry Pi is going to function as an MQTT broker.   

> An MQTT broker is primarily responsible for receiving all messages, filtering them, deciding "who" is interested in them, and then sending the messages to all subscribed clients. [SOURCE](http://www.hivemq.com/blog/mqtt-essentials-part-3-client-broker-connection-establishment)

To get more specific to our project, the Raspberry Pi, as an MQTT broker, is going to wirelessly receive the readings from the CO2 sensor, the water level sensors, the PH sensor, and the EC sensor.  Through a little black magic, it will then report these readings to a digital interface so we can read them.
___
**Note:** _So far, MQTT probably doesn't sound that impressive.  The real power of MQTT, however, is in its simplicity and interoperability.  Imagine you have a system with multiple micro-controllers that all record data, store data, and complete tasks in different ways.  Now imagine that the appropriate response of each micro-controllers **depends on the current status of the other micro-controllers.** This quickly becomes a nightmare because each micro-controller must be listening to multiple other micro-controllers and, likely at the same time, sending data to multiple other micro-controllers.  Complexity increases exponentially._

_Now imagine, instead, if those micro-controllers simply transmitted data to certain "topics."  Maybe a "temperature" topic or a "pressure" topic.  Even further, imagine that there was a magic black box that could "subscribe" to these topics.  That magic black box could then receive any and all data of interest, process it however was desired, and send commands based on the results._

_Just like the micro-controllers, the black box could then send commands out on specific "topics."  Maybe these topics would be named "controller1" or "controller2".  Each micro-controller could then simply subscribe to the topic with their name. All the processing gets completed at a uniform location and in a uniform way.  The multitude of micro-controllers don't care what the other micro-controllers are doing or reporting, they only care what the black box reports to their subscribed topic.  The black box, in this case, will be a Raspberry Pi (the MQTT broker).  Admittedly, in this project, we will not be using the full power of the MQTT protocol; we won't be requiring one micro-controller to act based on the status of another micro-controller.  Instead, we'll simply use MQTT to send the data to a central location and then report it visually.  I just wanted to take a second to describe the real power of MQTT with the hopes that it might encourage someone to try a more challenging application._
___

Phew, enough description.  Back to building...

We need to download the open source MQTT broker software called Mosquitto to our Raspberry Pi.  To do this, head back to our friend the terminal and type the following command:

`sudo apt-get install mosquitto`

So far, we've only downloaded the broker to our Raspberry Pi.  This is great, but we'd like to easily test the MQTT system once we get it up in running.  For this, the Pi also needs the ability to be a client, not just a broker.  The following command downloads the necessary MQTT client software.  It will be more clear why this is necessary later.

`sudo apt-get install mosquitto-clients ` 

## Step 3 | Raspberry Pi as Wifi Hotspot

In order to communicate with our sensors we need the Raspberry Pi to become a Wifi Hotspot.  Once the Pi is creating it's own wireless network, we can then program the sensors to connect to this network and share data via MQTT.

