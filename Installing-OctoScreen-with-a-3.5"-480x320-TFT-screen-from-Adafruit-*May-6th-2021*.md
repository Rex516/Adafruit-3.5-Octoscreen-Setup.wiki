**Reference material I used for all the codes**

[Howchoo](https://howchoo.com/octoprint/3d-printer-octoprint-touchscreen#configure-the-touchscreen) for Adafruit 3.5" Touchscreen Drivers/Updating Raspberry Pi

[Z-Bolt Github](https://github.com/Z-Bolt/OctoScreen/wiki/Installing-OctoScreen-with-a-3.5%22-480x320-TFT-screen) for extra code in getting the 3.5" 
Touchscreen successfully working with Octoscreen

[Chris Riley Video](https://youtu.be/OJ59hXSyBoI) for touch rotation and preventing errors when booting up raspberry with Octoscreen

The touchscreen I'm using: [PiTFT Plus 480x320 3.5" Screen By Adafruit](https://www.amazon.com/dp/B017PDWNKE?psc=1&ref=ppx_yo2_dt_b_product_details)
and a [Raspberry Pi 4](https://www.amazon.com/dp/B07TC2BK1X?psc=1&ref=ppx_yo2_dt_b_product_details) 


This tutorial assumes you have a OctoPi installed with it being fully updated and working with your 3D Printer

Watch this [Tutorial](https://youtu.be/1RuasPvZhx0) from Howchoo to get your OctoPi setup -Kind of outdated but works the same way-

***

# Updating Raspberry Pi

Log into your OctoPi from CMD

`ssh pi@octopi`

`sudo apt-get update && sudo apt-get upgrade --yes`

`sudo reboot now`


***
# Installing Drivers for the 3.5" Adafruit Screen

`cd ~`

`wget https://raw.githubusercontent.com/adafruit/Raspberry-Pi-Installer-Scripts/master/converted_shell_scripts/adafruit-pitft.sh`

`chmod +x adafruit-pitft.sh`

`sudo ./adafruit-pitft.sh`

- Press **Option 4** for (PiTFT 3.5")

- Press **Option 3** for (270 degrees Landscape)

- When asked for console to appear on the PiTFT display say "**n**"

- When asked for the HDMI display to mirror to the PiTFT display say "**y**"

- Reboot when prompted 

***
# Now the extra code to to get the 3.5" to display correctly on OctoScreen

`sudo nano /boot/config.txt`

Change the hdmi_cvt line - Should be located at the very bottom

`hdmi_cvt=800 533 60 6 0 0 0`

Save, and then exit nano. How you save is (Ctrl+X, Y-Key, Enter-Key) This will ask you to save before existing and you say Yes for saving. Enter to finalize it and leave. 

Reboot again then reconnect to pi

`sudo reboot now`

`sudo apt-get install libgtk-3-0 xserver-xorg xinit x11-xserver-utils`

Reboot again then reconnect to pi

`sudo apt-get install git build-essential xorg-dev xutils-dev x11proto-dri2-dev`

Reboot again then reconnect to pi

`sudo apt-get install libltdl-dev libtool automake libdrm-dev`

Reboot again then reconnect to pi

`git clone https://github.com/ssvb/xf86-video-fbturbo.git`

`cd xf86-video-fbturbo`

`autoreconf -vi`

`./configure --prefix=/usr`

`make`

`sudo make install`

`sudo cp xorg.conf /etc/X11/xorg.conf`

Reboot

***
# Now to install OctoScreen Code is valid as of May 6th, 2021 - May change over time

`wget https://github.com/Z-Bolt/OctoScreen/releases/download/v2.7.3/octoscreen_2.7.3_armhf.deb`

`sudo dpkg -i octoscreen_2.7.3_armhf.deb`

***

# Adjusting the resolutions

`sudo nano /etc/octoscreen/config`

Change

`OCTOSCREEN_RESOLUTION=`

to

`OCTOSCREEN_RESOLUTION=800x533`

Save, and then exit nano. How you save is (Ctrl+X, Y-Key, Enter-Key) This will ask you to save before existing and you say Yes for saving. Enter to finalize it and leave. 

`sudo reboot now`

Now reboot again.


***

# Touch Screen Fixing

`cd /usr/share/X11/xorg.conf.d/`

`ls`

`sudo nano 40-libinput.conf`

Now navigate down to a piece of code that looks like this

![](https://i.imgur.com/p4JlJ2d.png)

And change it to look like this 

![](https://i.imgur.com/086PaHG.png)

Use this code though

`Option "TransformationMatrix" "0 -1 1 1 0 0 0 0 1"`

now reboot

`sudo reboot`

***
# To prevent any errors from not booting up command

`sudo nano /etc/rc.local`

Scroll all the way down

Above exit 0 add in a line of code then save and exit

`systemct1 start octoscreen`

![](https://i.gyazo.com/5772299bbbe0c8a1e84e871b5567ab77.png)

Save, and then exit nano. How you save is (Ctrl+X, Y-Key, Enter-Key) This will ask you to save before existing and you say Yes for saving. Enter to finalize it and leave. 

