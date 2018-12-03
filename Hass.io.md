Hass.io is the remote monitoring service that uses a pi. To install Hass.io you click on this link 
https://github.com/home-assistant/hassos/releases/download/1.13/hassos_rpi3-64-1.13.img.gz

After you install Hass.io folder you have to use Etcher flash an SD card with the download imaged. Etcher can be installed here 

https://www.balena.io/etcher/

After you flash the image to the SD card plug the SD card into your pi3 and turn it on.

If your router supports mDNS you can click this link to get to the set up guide and set up your Hass.io.

http://hassio.local:8123

Hass.io you find your ip from your router, to get to your router you have to type 192.168.0.1 or 192.168.1.1 into the top search bar on your browsing service. After you get into the settings on your router you have to find the IP for the Hass.io under the device info tab. and type http://(IP of the PI):8123

![random](https://github.com/nclaan/greenhouse_automation/blob/master/images/Hassio.png)