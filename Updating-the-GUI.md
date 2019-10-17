If a change is made to the GUI, extra steps must be performed to make sure the GUI runs on startup again.

1. Remove the existing GUI files:

```
cd ~
rm -rf webserver/
```

2. Download new GUI files using the method described in [Pushing files to the Pi](#pushing-files-to-the-pi) or by regaining internet connection and then pulling them from Github.

3. Make sure the folder structure is as follows: `~/webserver/app.py`

4. Set the permissions of the server start script:

```
chown pi webserver/app.py
chmod +x webserver/app.py
```

5. Reboot Pi.

6. If changes have been made to the underlying SCUTE library, make sure to [update that too](updating-scute).

## Setting GUI to run on boot

If you're setting up the GUI for the first time on a fresh Pi (not using the provided image), you will have to also set up the system service which starts the Flask server on boot.

1. Set app.py permissions:

```
chown pi webserver/app.py
chmod +x webserver/app.py
```

2. Navigate to the services folder:

```
cd /etc/systemd/system/
```

3. Create a new service:

```
sudo nano horizongui.service
```

Include the following text, correcting the directories if they don't match the location of the GUI start script:
```
[Unit]
Description=Arribada Horizon GUI
After=network.target

[Service]
User=pi
WorkingDirectory=/home/pi/webserver/
ExecStart=/usr/bin/python /home/pi/webserver/app.py
Restart=always

[Install]
WantedBy=multi-user.target
```

4. Set the service file's permissions:

```
sudo chmod 644 horizongui.service
```

5. Reload the service daemon so it refreshes its list of services:

```
sudo systemctl daemon-reload
```

6. Start the Flask server:

```
sudo systemctl start horizongui
```

7. Check it's running correctly:

```
sudo systemctl status horizongui
```

8. If no errors appear, set the new service to run on boot:

```
sudo systemctl enable horizongui
```