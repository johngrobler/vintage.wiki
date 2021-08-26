### Configuration Steps:
1. Use the Raspberry Pi Imager utility to load Raspberry Pi OS Lite (32 bit) onto a 2GB or larger micro SD card:

![](https://github.com/johngrobler/vintage/blob/main/wiki-images/xtsarpi-os.png)

2. Insert the micro SD card into the RPi Zero W, connect an USB keyboard and HDMI monitor and login with the default credentials: `pi / raspberry`

3. Execute the `sudo raspi-config` command and configure the following: 
* Connect the RPi to WiFi via Network Options > Wireless LAN.
* Enable SSH via Interfacing Options > SSH.
* Disable serial terminal access and enable the serial interface via Interfacing Options > Serial.

![](https://github.com/johngrobler/vintage/blob/main/wiki-images/xtsarpi-config.png)

4. Return the the CLI and execute `ifconfig` to retrieve the wlan0 IP address, connect to this IP via SSH.

5. On your Windows PC, download a copy of bximage.exe from [Bochs](https://bochs.sourceforge.net) (direct link [here](https://github.com/johngrobler/vintage/blob/main/wiki-files/bximage.exe)).

6. 