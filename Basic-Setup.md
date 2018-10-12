**This page will give a basic idea of what this project uses.**

To flash to the esp8266 on Linux i had to run Arduino IDE as a root, to do this find the file install location then typing the directory in terminal with sudo in front. http://arduino.esp8266.com/stable/package_esp8266com_index.json this is what I have to type.

Using Hassbian

Going to use mosquito protocol AKA MQTT

MQTT will also be used to document data from greenhouse.

ESP8266 Wifi-Duinos

Download latest version for Linux through the Arduino website, DO NOT GO THROUGH SYNAPTIC PACKAGE MANAGER.

Board Manager Settings:

Board Manager Link http://arduino.esp8266.com/stable/package_esp8266com_index.json *Copy and Paste into Preferences, then enter board manager and install the esp8266 board. Use Board NodeMCU 1.0. For Programmer Use AVRISP mkll. 

Use Serial Monitor to see errors in the code or see what is going on as it is running.

Current Equipment in Use:

1 relay, 1 pump, 12 fans, 3 temperature sensors, 3 Wifi-Duinos