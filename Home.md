# Welcome to the flood-precautionary-bot wiki!
Every monsoon, many cities in the world effectively get paralyzed due to heavy rains. Although the Meteorological Department provide blanket warnings, they have limited resources. To help understand flooding at a street level more data is needed on the streams, canals and sewers. The Flood Precautionary Bot project aims to show how to prevent loss of life and property locally by the Internet of Things using embedded systems with sensors. When a condition of flood occurs, the device will: send out a tweet(Twython), make an FB post, send an email (SSMTP). Also a WhatsApp autoreply bot (Yowsup2) is made that tells the distance of water and status of flood in real time.

***
## Items required
1. Raspberry Pi (Preferably model 2 or 3).
2. HC-SR 04 ultrasonic sensor
3. A working phone connection
4. Wi-Fi module for raspberry pi
5. Connecting wires

***

## Setup:
There are a lot of things that need to be setup. First we need to start the Raspberry Pi and install an OS in it, configure it with the Wi-Fi module. I had no experience doing all this but there are tonnes of tutorials out there which you can use to do it.
I'm gonna just list all the tutorials that I used and combined them for my project.

* [Raspberry Pi setup](http://www.circuitbasics.com/raspberry-pi-basics-setup-without-monitor-keyboard-headless-mode/) 
* [Twython Setup](http://www.makeuseof.com/tag/how-to-build-a-raspberry-pi-twitter-bot/)
* [Using the ultrasonic sensor](https://www.modmypi.com/blog/hc-sr04-ultrasonic-range-sensor-on-the-raspberry-pi)
* [Sending an email](https://www.youtube.com/watch?v=0kpGcMjpDcw)
* [WhatsApp initialization](http://www.instructables.com/id/WhatsApp-on-Raspberry-Pi/)
* [WhatsApp code logic](https://github.com/tgalal/yowsup/wiki/Sample-Application)

All these tutorials are standalone tutorials for various things. I looked at them, learned from them and use the concepts for my project. 

## System Working:
## Results:
* [Twitter](https://twitter.com/BaadhAayi)
* [Facebook](https://www.facebook.com/Baadh-Aayi-1801602783392208/)