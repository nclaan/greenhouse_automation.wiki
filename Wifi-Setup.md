We need to broadcast WiFi out to the greenhouse to have the esp32's/esp8266's broadcast data back to us, to do this we have set up a pi 3 with an 2.4/5 GHz WiFi adapter pluged into the pi ( https://www.amazon.ca/Flenco-600Mbps-Wireless-Supports-10-4-10-11/dp/B078MMBBY4/ref=sr_1_2_sspa?keywords=2.4+ghz+wifi+adapter&qid=1553694999&s=gateway&sr=8-2-spons&psc=1 ). The pi will be inside the greenhouse with a directional antenna pointed towards the router inside, and it will receive and send to the school.

The drivers for the WiFi adapter do not come with the pi and are not official drivers, to get the drivers for the WiFi adapter go to this link ( https://www.max2play.com/en/forums/topic/howto-raspberry-pi-3-realtek-802-11ac-rtl8812au/ ) and and follow the instructions.

The WiFi being used is a hidden network and the pi would not connect automatically, to fix this we created a folder in Local Disk>etc>wpa_supplicant using nano wpa_supplicant.conf and you paste this inside the folder you just made.

country=US
ctrl_interface=DIR=/var/run/wpa_supplicant GROUP=netdev
update_config=1 
network={
        scan_ssid=1
        ssid="Your Hidden SSID"
        psk="Your SSID's Password"
        key_mgmt=WPA-PSK }

Input the information of the hidden network into the appropriate slots and save then you connect manually first and after that every restart will automatically connect.