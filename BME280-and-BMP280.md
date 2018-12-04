
For future note:

vcc = 3 Volts

gnd = Ground

SDO = Serial Data Out


![](https://github.com/nclaan/greenhouse_automation/blob/master/images/BME280_wiring_diagram.png)

After you have wired your BME280 like the diagram, you need the library, to get this you go to to the Arduino IDE and hit the sketch header, go to the include library drop down menu and go to manage libraries. after this type adafruit BME280 and download the library.

You also need to get the adafruit unified sensor, to get this you you go back to the library manager and type adafruit unified and then download adafruit unified sensor.   

After you have done this to get the code we tried you have to hit open new file then go into the libraries dropdown menu, then go into Adafruit_Unified_Sensor and select Adafruit_BME280_Library-master and select bme280test as shown in the picture.

![](https://github.com/nclaan/greenhouse_automation/blob/master/images/BME280_code_path.jpg)

The BMP280 is the worse version of the BME280 sensor, to use the BMP280 you wire it the same way as the BME280 but you need a different library.

![](https://nettigo.eu/system/images/2382/original.jpg?1503322940)

You can find the Arduino library by going into the sketch header on the Arduino IDE, then go into include library and hit manage libraries after this type adafruit BMP280 and install the library