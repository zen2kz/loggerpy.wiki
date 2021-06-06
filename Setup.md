Welcome to the loggerpy wiki!


Here is an article how to set up the Flask service in linux on boot

https://stackoverflow.com/questions/57031864/running-flask-app-automatically-after-boot-does-not-work-correctly/57032212

Create the following file /etc/systemd/system/my_project.service:

```
[Unit]
Description=My Project
After=network.target

[Service]
WorkingDirectory=/home/pi/project/
ExecStart=/usr/bin/python /home/pi/project/script.py
Restart=always

[Install]
WantedBy=multi-user.target
```

Then you can run:
```
sudo systemctl start my_project    
sudo systemctl status my_project
```
If bad, tweak and try:

```
sudo systemctl restart my_project
sudo systemctl status my_project
```

If Good:
```
sudo systemctl enable my_project
```
Reboot your pi and verify it all works.


***


Setting a static MAC Address

https://raspberrypi.stackexchange.com/questions/68513/pi-using-a-random-mac-address-after-every-reboot-how-do-i-stop-this-behavior

```sudo apt-get remove network-manager```
or
```
sudo nano /boot/config.txt
``` 
and add
```
smsc95xx.macaddr=B8:AA:BC:DE:F0:12
```
https://raspberrypi.stackexchange.com/a/107448

***

Load as AP when no networks

https://raspberrypi.stackexchange.com/questions/83661/pi-to-make-its-own-wlan-ap-if-not-connected-to-home-router
https://davesteele.github.io/comitup/
https://www.raspberryconnect.com/projects/65-raspberrypi-hotspot-accesspoints/157-raspberry-pi-auto-wifi-hotspot-switch-internet

https://github.com/sabhiram/raspberry-wifi-conf


***
Wifi Connect

https://planb.nicecupoftea.org/2019/01/11/balenas-wifi-connect-easy-wifi-for-raspberry-pis/

***
RTC

https://thepihut.com/blogs/raspberry-pi-tutorials/17209332-adding-a-real-time-clock-to-your-raspberry-pi