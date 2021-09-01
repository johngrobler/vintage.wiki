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

5. Update your Raspberry Pi OS installation: `sudo apt update; sudo apt full-upgrade`

6. Install DOSBox: `sudo apt install dosbox`

7. Run `dosbox` directly on the RPi which will create the */home/pi/.dosbox/dosbox-0.74-2.conf* file.

8. If key-presses are registering incorrectly, restart the RPi and set `usescancodes=false` in the config file mentioned above.

9. Generate a blank 2GB hard drive image with a tool such as bximage.exe (from Bochs) or DOSBox-X.  
Alternatively download this compressed empty 2GB HDD image created in DOSBox-X: [dos.zip](https://github.com/johngrobler/vintage/blob/main/wiki-files/bximage.exe)  
`IMGMAKE c:\DOSBox-X\dos.img -t hd_2gig`  

![](https://github.com/johngrobler/vintage/blob/main/wiki-images/xtsarpi-dosboxx.png)

10. Download the three MS-DOS 6.22 floppy disk image files and rename to dos622d1.img, dos622d2.img and dos622d3.img.

10. Transfer the dos.img file and three floppy disk images to your RPi and extract/copy to */home/pi/.dosbox/*

11. Add to the bottom of your */home/pi/.dosbox/dosbox-0.74-2.conf* file on the RPi:  
`imgmount 2 /home/pi/.dosbox/dos.img -size 512,63,64,1023 -fs none`  
`boot "/home/pi/.dosbox/dos622d1.img" "/home/pi/.dosbox/dos622d2.img" "/home/pi/.dosbox/dos622d3.img"`

12. Start DOSBox on your RPi which should now boot the the MS-DOS 6.22 Setup program.



8. From within DOSBox, create a new blank 2GB hard disk image: ``



5. On your Windows PC, download a copy of bximage.exe from [Bochs](https://bochs.sourceforge.net) (direct link [here](https://github.com/johngrobler/vintage/blob/main/wiki-files/bximage.exe)).

6. 