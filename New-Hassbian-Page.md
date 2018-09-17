To install Hassbian go to their main website (https://www.home-assistant.io/docs/installation/hassbian/installation/)
and follow their directions to download Hassbian. Make sure you have a minimum of a 32GB SD card. 

Go to this link (https://github.com/home-assistant/pi-gen/releases/tag/untagged-8e6074a6a6dbf5ed52ca) and download image_2018-06-23-Hassbian.zip. after you download this extract it and you will find an .iso you will use with Etcher. 

Download Etcher at this link (https://etcher.io/) to flash Hassbian image onto your SD card.

After you downloaded Etcher run it and select the .iso file from the location you extracted it from and then hit the flash button.

Insert the SD card into your pi and log in with the login name of :pi and the password of :raspberry and then ssh into it with your desktop using the command $ ssh pi@ip-address-of-pi in the terminal.

Once you have ssh into your pi do $ cd .. and then use $ cd /home/homeassistant/.homeassistant/. if there is no files there type the command $ sudo systemctl start install_homeassistant.service.

After this we went into sudo raspi-config and go into localization options and change WI-Fi country to your country and then we went to Wi-Fi and set up an ssid and passphrase.