To save installing all requirements for the Horizon backend tools and the GUI webserver, an image file is provided in this repository which has all these installed and previous networking setup done.

Once the image has been applied you will need to communicate with the Pi to verify it was successful. You can do this directly by attaching a monitor and a keyboard, or by establishing an SSH connection over the network. Use SSH if you don't possess a spare keyboard and HDMI monitor.

1. Plug microSD card and reader into your machine.

2. Open Balena Etcher

![](https://raw.githubusercontent.com/arribada/horizon-gui-portal/master/wiki_images/01_etcher.png)

The Balena Etcher is an application which can apply image files to drives (such as the microSD card).

3. Select the downloaded image file.

4. Set the selected drive to the card (this should happen automatically). Use the drive size to work out if the correct drive has been inserted.

![](https://raw.githubusercontent.com/arribada/horizon-gui-portal/master/wiki_images/02_etcher2.png)

5. Press "Flash!" and wait for process to complete.

6. Insert flashed microSD into the Pi.


***
### The applied image has the SSH setup described [here](connecting-to-your-pi-over-ssh) already completed. This means that the Pi can either be communicated with directly using the keyboard and monitor, or remotely from another machine on your network.
***


### Direct connection:

7. Attach the monitor and keyboard into Pi **BEFORE** powering it on.

8. Power on the Pi.

9. Enter default login information:

   _Username_: pi

   _Password_: raspberry

10. Verify flash was a success by running command `ls`. Two folders should be present, `webserver` and `tools`. These are the GUI and the Python tools.

### SSH connection:

7. Attach ethernet cable to Pi.

8. Power on the Pi.

9. Open a command line/terminal window.

10. Connect to the Pi over SSH with a SSH client such as PuTTY, or by using the command:

```
ssh pi@raspberrypi
```

11. Enter default login information:

    _Username_: pi

    _Password_: raspberry

![](https://raw.githubusercontent.com/arribada/horizon-gui-portal/master/wiki_images/03_login.png)

12. Verify flash was a success by running command `ls`. Two folders should be present, `webserver` and `tools`. These are the GUI and the Python tools:

```
pi@raspberrypi:~ $ ls
tools  webserver
```

13. Once flashed and running, your Pi will begin to broadcast as a wireless hotspot called `ArribadaHorizon`:

![](https://raw.githubusercontent.com/arribada/horizon-gui-portal/master/wiki_images/04_wifi.png)

14. Connect to this hotspot using the password `arribada` (you will lose internet access while connected to the hotspot).

15. Once connected, access the GUI by attempting to access any website using your browser of choice.