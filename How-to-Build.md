# Build Steps Overview

1. [Get your Raspberry Pi up and running](https://github.com/cbrum11/automated-hydroponics/wiki/How-to-Build#step-1--getting-the-raspberry-pi-up-and-running)
2. [Create and test an MQTT server on the Raspberry Pi (Mosquitto)](https://github.com/cbrum11/automated-hydroponics/wiki/How-to-Build#step-2--creating-and-testing-an-mqtt-server)
3. [Get the Raspberry Pi to act as a Wifi Hotspot](https://github.com/cbrum11/automated-hydroponics/wiki/How-to-Build#step-3--raspberry-pi-as-wifi-hotspot)
4. [Build and test Water level Monitoring system](https://github.com/cbrum11/automated-hydroponics/wiki/How-to-Build#step-4--build-and-test-water-level-monitoring-system)
5. [Use Node-Red to build visual gauges](https://github.com/cbrum11/automated-hydroponics/wiki/How-to-Build#step-5--use-node-red-to-build-visual-gauges)
6. [Build and test CO2 system](https://github.com/cbrum11/automated-hydroponics/wiki/How-to-Build#step-6--build-and-test-co2-system)
7. [Use Node-Red to add more visual gauges](https://github.com/cbrum11/automated-hydroponics/wiki/How-to-Build#step-7--use-node-red-to-built-more-visual-gauges)
8. [Build and test EC/PH system](https://github.com/cbrum11/automated-hydroponics/wiki/How-to-Build#step-8--build-and-test-ecph-system)
9. [Use Node-Red to add more visual gauges](https://github.com/cbrum11/automated-hydroponics/wiki/How-to-Build#step-9--use-node-red-to-built-more-visual-gauges)

# Don't Worry, You Got This...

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

Nice job.  Your Pi should be up to date.  Onward to Step 2!

## Step 2 | Creating and Testing an MQTT Server

So, most people have never heard of MQTT, but today's your lucky day, because it will change your life.  Basically, MQTT is a lightweight messaging protocol that allows all sorts of wireless devices to communicate effectively.  It's easy to learn and has available libraries for all the popular languages.  What's not to love?

Your Raspberry Pi is going to function as an _**MQTT BROKER**_.   

> An MQTT broker is primarily responsible for receiving all messages, filtering them, deciding "who" is interested in them, and then sending the messages to all subscribed clients. [SOURCE](http://www.hivemq.com/blog/mqtt-essentials-part-3-client-broker-connection-establishment)

To focus on this project, the Raspberry Pi (as an MQTT broker) is going to wirelessly receive the readings from the CO2 sensor, the water level sensors, the PH sensor, and the EC sensor.  Through a little black magic, it will then report these readings to a digital interface so we can read them.
___
**Note:** _So far, MQTT probably doesn't sound that impressive.  The real power of MQTT, however, is in its simplicity and interoperability.  Imagine you have a system with multiple micro-controllers that all record data, store data, and complete tasks in different ways.  Now imagine that the appropriate response of each micro-controller **depends on the current status of the other micro-controllers.** This quickly becomes a nightmare because each micro-controller must listen to multiple other micro-controllers and (likely at the same time) send data to multiple other micro-controllers.  Complexity within the code increases exponentially._

_Now imagine, instead, if those micro-controllers simply transmit their data to certain "topics."  Maybe a "temperature" topic, or a "pressure" topic (or a "unicorn" topic).  Even further, what if there was a magic raspberry colored box that could "subscribe" to these topics.  That magic box could then receive any and all data of interest, process it however was desired, and send commands based on the results._

_Just like the micro-controllers, the magic box would send the commands to specific "topics."  Maybe these special topics would be named "controller1" or "controller2".  Each micro-controller "client" could then simply "subscribe" to the topic with their name. All the processing gets completed at a uniform location and in a uniform way.  The chatty micro-controllers don't care what the other micro-controllers are doing anymore, they only care what the magic box publishes on their subscribed topic._  

_The magic box, in this case, is obviously the Raspberry Pi (the **MQTT broker**).  Admittedly, in this project, we will not be using the full power of the MQTT protocol; _**we won't be requiring one micro-controller to act based on the status of another micro-controller.**_  Instead, we'll simply use MQTT to send the data to a central location and then report it visually.  This was a long aside, but I wanted to communicate the real power of MQTT so that hopefully you will be encouraged to use it in more challenging applications._
___

Phew, enough description.  Back to building...

We need to download the open source MQTT broker software called Mosquitto to our Raspberry Pi.  To do this, head back to our friend the terminal and type the following command:

`sudo apt-get install mosquitto`

So far, we've only downloaded the broker to our Raspberry Pi.  This is great, but we'd like to easily test the MQTT system once we get it up in running.  For this, the Pi also needs the ability to be an MQTT client, not just a broker (This will make more sense later).  The following command downloads the necessary MQTT client software.

`sudo apt-get install mosquitto-clients`

Wonderful!  What you probably didn't realize is as soon as your first command finished (downloading the Mosquitto broker), it also started an instance of that broker on your Raspberry Pi.  In other words, your Pi should currently be acting as an MQTT broker. In order to test this, open **TWO DIFFERENT** terminal windows.  You can think of each of these terminal windows as a publisher and a subscriber.  The publisher yells and the subscriber listens. 

In one of the terminal windows enter the following command to create the subscriber and begin listening:

`mosquitto_sub -h localhost -t "sensor/unicors"`

**Here's a breakdown of what this code just did...**

`mosquitto_sub` --> creates a MQTT client that wants to subscribe to a topic
 
`-h localhost` --> signifies where we want to look for the topic (this will usually be an IP address).  In our case, (because this is just a test run) we are running the broker and the client on the same machine.  localhost is therefore used in place of an IP address.

`-t "sensor/unicors"` --> signifies the topic we have just subscribed to is "unicorns" and it's categorized under "sensors"

_**BOOM.**_  You've now created a client that is listening for anything that publishes to the topic "unicorns".  (This publisher will obviously be a sensor that yells out when it sees a unicorn)

**Now in your OTHER blank terminal window, enter the following command to create the publisher and publish a message:**

`mosquitto_pub -h localhost -t "sensor/temperature" -m 22.`

`mosquitto_pub` --> Creates a publisher client

`-h localhost` --> As mentioned earlier, signifies where we want to broadcast the message (this will usually be an IP address).  In our case, (because this is just a test run) we are running the broker and the client on the same machine.  localhost is therefore used in place of an IP address.

`-t "sensor/temperature"` --> signifies the topic we have just published to is "unicorns" and it's categorized under "sensors"

`-m '1 Rhino, 0 Unicorns'` --> publishes the message that the sensor has only seen 1 Rhino and 0 Unicorns (tough day).

The whole point here is that as soon as you enter the publisher command and press enter, you should see the message text pop up on the **SUBSCRIBER** terminal window.  If this happens, congratulations!  You've just created your first MQTT broker, subscriber, publisher system.  Now it's time to do something a bit cooler than just talk between terminal windows on the same machine.  On to Step 3...

**Note:**  _MQTT has many more options you can choose when subscribing or publishing messages.  You can also set up a unique broker configuration file to experiment with security and message storage options.  We won't need these options for this project, but see this [MQTT RESOURCE GUIDE](https://mosquitto.org/documentation/) for more information if you're interested._

## Step 3 | Raspberry Pi as Wifi Hotspot

In order to communicate with our sensors we need the Raspberry Pi to become a Wifi Hotspot (Access Point).  Once the Pi is creating it's own wireless network, we can then program the sensors to connect to the MQTT broker on this network, sharing data with MQTT just like we did between the terminal windows.

Lucky for us, this [FLAWLESS RASPBERRY PI DOCUMENTATION](https://www.raspberrypi.org/documentation/configuration/wireless/access-point.md) holds our hand and walks us through the process.

When you finish this step, grab your phone or laptop and see if you can connect to the wireless network you just created.  If it works, hop on over to Step 4!

**NOTE:**  _Understand that when you complete this and restart your Pi, you will no longer be able to connect to the internet with your Pi without going back to the original settings.  Your Pi is now sending out it's own wireless network signal.  It is NOT connected to the greater World Wide Web, only creating a small local network where other devices can connect to it.  To return to regular internet connectivity with your Pi, undo the changes you made to the files, stop the Hostapd service, and restart your network.  These commands will be helpful:_

`sudo service hostapd stop`

`sudo service networking restart`

## STEP 4 | Build and Test Water Level Monitoring System

How you build your physical water level device is up to you.  Most hydroponic systems have a sump tank, so the below design works well.  The entire pipe (with sensors attached) is placed inside the sump tank.  The "broken finger switches" below the water level remain closed because they float.  When the water level falls, the switch drops and opens the circuit. The switches used can be ordered [HERE](https://www.amazon.com/Aiskaer-mounted-Aquarium-Horizontal-Sensor-Black/dp/B01J3WGAYU/ref=sr_1_1?ie=UTF8&qid=1503728223&sr=8-1-spons&keywords=water+level+switch&psc=1).

![Water Level Diagram](https://github.com/cbrum11/automated-hydroponics/blob/master/IMG/Water%20Level%20Diagram.PNG?raw=true)

I'll assume, at this point, you've created a three switch water level device that is compatible with your hydroponic system.  Now it's time to get acquainted with your lovely [WEMOS](https://wiki.wemos.cc/products:d1:d1_mini_pro).  We haven't spoken much about the Wemos, but it might be the coolest part of the project.  It's simply a repackaged ESP8266 wireless module.  The ESP8266 is an incredible wifi capable module on its own, the only problem is that uploading code to an ESP8266 is often a nightmare.  The Wemos takes care of this issue by including an easy way to interface with a computer.  Trust me on this one, don't get an ESP8266, spend the extra $1 and buy a Wemos.

Now, before we start diving into the schematic and wiring all your switches, we want to upload our water level control code to the Wemos.  We do this before we create the circuit because it's possible to run into issues flashing the Wemos if certain pins are grounded.  Once again, just trust me on this, it'll save you a few hours of troubleshooting when your Wemos locks up (never happened to me, swears).

First [download the Arduino IDE](https://www.arduino.cc/en/Main/Software).  If you don't know what Arduino is or why it's the greatest thing since sliced bread, read [THIS](https://www.arduino.cc/en/Guide/Introduction) and get acquainted.  After completing that, it's important to note that the code provided with this project is not just dependent on the Arduino language, but also on the ability of the Arduino IDE to recognize the Wemos.  Thus we need to [do a few more things](http://www.instructables.com/id/Programming-the-WeMos-Using-Arduino-SoftwareIDE/).

Once you complete the above tasks, understand how to upload new sketches to your Wemos, and verify your Wemos is working properly, it's time to upload the "[Water_Level_Monitoring.ino](https://github.com/cbrum11/automated-hydroponics)" code to the Wemos.  Simply download the file, open it in the Arduino IDE, and upload the sketch.  Once you finish that, we finally get to build the circuit.

**NOTE:**  _You need to change 3 variables in the code to match your current network environment.  The NETWORK SSID NAME, the NETWORK PASSWORD, and the MQTT SERVER IP ADDRESS.  These should match the decisions you made earlier when setting up your Raspberry Pi as a wireless access point._

When building the circuit, in addition to the Wemos and switches, you will also need a [BUZZER](https://www.adafruit.com/product/1536?gclid=EAIaIQobChMIxf60vc711QIVBbjACh1FBAVhEAQYASABEgJP8fD_BwE) to function as an audible alarm and a [TRI-COLOR LED](https://www.adafruit.com/product/159?gclid=EAIaIQobChMIuOiEzc_11QIVQhppCh1ctgpCEAQYASABEgJ99PD_BwE) to function as a visual alarm.  The below schematic should assist you in wiring everything up.  If you are new to electronics or have trouble understanding schematics, feel free to contact me through creating an [ISSUE](https://github.com/cbrum11/automated-hydroponics/issues).  I'd be happy to help.

![Water Level Schematic](https://raw.githubusercontent.com/cbrum11/automated-hydroponics/4c0c1e45371607655dce4b3190230d195d0a4e2d/IMG/Schematics/Water%20Level%20Monitoring%20Sch.png)

## Testing The Water Level System

You haven't forgotten about our old friend the Raspberry Pi have you?  Good, because now she's back in the game.  Before the water level system can work properly, you need to check two things; that your Raspberry Pi is still acting as a Wifi Hotspot, and that the Mosquitto broker is still running.

The status of the Pi network should be easily observed through simply looking for the network with your phone or laptop.  To see if an instance of the Mosquitto broker is running, simply type:

`sudo /etc/init.d/mosquitto start`

If the broker was already running it will give you an error.  If it wasn't running, it will start a new instance.

Now in a new terminal window type the command:

`mosquitto_sub -h YOUR_NETWORK_IP -t "sensor/waterlevel/status"`

If you've done everything correct, _**this is the moment of the truth**_.  You should be able to open and close the broken finger switches on your water level device and see that data transmitted wirelessly to your Raspberry Pi terminal window.  Depending on which switch you're operating, you should see "**LOW**", "**MEDIUM**", or "**HIGH -- OVERFLOWING!!!**".  

You can also subscribe to a "sensor/waterlevel/value" topic.  This topic is meant to report the amount of gallons remaining in the tank.  Obviously, this will be specific to your system.  If you'd like to use this feature, you will need to do the math based on how big your tank is and edit the code accordingly.

If you made it this far, pat yourself on the back.  Let's be honest though, the terminal window is a pretty lame place to visualize data.  We need a cool graphics interface and the ability to do fun things with that data.  That's where Step 5 comes in!

## Step 5 | Use Node-Red to Build Visual Gauges

# -WORK IN PROGRESS-

## Step 6 | Build and Test CO2 System

# -WORK IN PROGRESS-

![CO2 Schematic](https://github.com/cbrum11/automated-hydroponics/blob/master/IMG/Schematics/CO2%20Subsystem%20Sch.png?raw=true)

## Step 7 | Use Node-Red to Built More Visual Gauges

# -WORK IN PROGRESS-

## Step 8 | Build and Test EC/PH System

# -WORK IN PROGRESS-

## Step 9 | Use Node-Red to Built More Visual Gauges

# -WORK IN PROGRESS-