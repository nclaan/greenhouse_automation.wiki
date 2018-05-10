Using Hassbian

Going to use mosquito protocol AKA MQTT

ESP will always run it's own program, 8MQTT will take over if necessary to allow manual override.

MQTT will also be used to document data from greenhouse.

ESP could be hardwired/coded with the data set to allow them to do their own thing or allow the MQTT to send the data from the pi.

DHCP Server used so each ESP can have their own IP's

WEMOS DI minipro can host MQTT. *But they will mostly do nothing.*

Yield Code specific to esp8266 will be used

Every 7 seconds the watchdogs intervene and do a hardware reset. Every 3 second if nothing is called it will do a software reset