When you want to install add-on you need to go to the components tab of the hassbian website. https://www.home-assistant.io/components/ Then take the parts you want in the code and take it to the pi with hassbian installed on it. You will need to find the file configuration.yaml. This can be difficult but if you go to the website made by the pi and click the tab with the i under the developer tools tab. The .homeassistant folder will be hidden if you try to find it, so either use a sudo or just cd into it. Make sure to use the same amount of space as you see on the site to make sure it works fine. 

If it doesn't work one of two things will happen. The site will notice you tried to install something and say that it is not installed right or the site will not work. If this happens it probably has a conflict somewhere in the code or it is done so poorly the site doesn't know what to do.

To update the site with your edits on the pi you will need to restart the pi.

Learning how to use add-ons properly is and will be hard, so feel free to edit this page.

The hassbian pi’s username is pi and the password is raspberry

After you are done this go to this website ( https://www.home-assistant.io/docs/installation/hassbian/common-tasks/ ) and type the command $ hassbian-config show and then type $ sudo hassbian-config install mosquitto

After this we did the command $ sudo hassbian-config install configurator

In order to get to this location and edit the configurator you type:
$ cd .. 
$ cd homeassistant 
$ sudo nano ./configuration.yaml

We typed this to get to the online configurator
( 
panel_iframe:
  configurator:
    title: Configurator
    icon: mdi:wrench
    url: http://192.168.0.100:3218 (the ip is dependent on your Pi's ip)

) into the configuration.yaml file. 



To access the configurator from online you type the ip of the pi and the port :3218 into your online browser.

Then to boot the configurator at the reboot of a pi, you have to type $ crontab -e into the terminal and then select item number two, also known as nano text editor. After you have done this type 
$ @reboot /home/homeassistant/configurator.py


