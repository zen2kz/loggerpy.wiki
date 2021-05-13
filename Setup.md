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