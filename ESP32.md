(https://github.com/nclaan/greenhouse_automation/blob/master/images/esp32.jpg)
The esp32 is a newer version of the esp8266, it is a dual core chip with 240 MHz frequency, 4 MB of flash memory,and it has Bluetooth capabilities. The pin layout is on the bottem of the chip or you can use this image to see the pin layout on the esp32. 
(https://github.com/nclaan/greenhouse_automation/blob/master/images/nodemcu_esp32_pin.jpg)

To get the board manager and libraries into Arduino IDE you go to this link ( https://github.com/espressif/arduino-esp32/blob/master/docs/arduino-ide/boards_manager.md ) and copy the stable release link ( https://dl.espressif.com/dl/package_esp32_index.json ) and paste it into Additional Boards Manager URLs. To get there you hit the file drop down menu and go into preferences to have more than one board separate the URLs by a comma. 

After you have input the URL into the right area go into you board manager by hitting the tool's drop down menu and clicking board manager, after you are into the board manager type esp32 into the search bar and scroll to the bottem of the screen and hit install WEDO 2.0 BLE for esp32

(https://github.com/nclaan/greenhouse_automation/blob/master/images/How%20to%20install%20esp32.png)