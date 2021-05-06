Reference material I used for all the codes: [Howchoo](https://howchoo.com/octoprint/3d-printer-octoprint-touchscreen#configure-the-touchscreen) and [Z-Bolt Github](https://github.com/Z-Bolt/OctoScreen/wiki/Installing-OctoScreen-with-a-3.5%22-480x320-TFT-screen)

The screen I'm using: [PiTFT Plus 480x320 3.5" Screen By Adafruit](https://www.amazon.com/dp/B017PDWNKE?psc=1&ref=ppx_yo2_dt_b_product_details)
I am also using Raspberry Pi 4 


**This tutorial assumes you have a OctoPi installed with it being fully updated**
-Nothing more, Nothing Less 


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

Reboot when prompted 