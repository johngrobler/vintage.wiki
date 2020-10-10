### Environment:
* **Server:** Windows Server 2019 Standard, OpenVPN 2.4.9 (x64)
* **Clients:** Raspberry Pi 3 or 4, Raspberry Pi OS, OpenVPN 2.4.7 (arm)

### Configuration Steps:
1. Download and write the latest Raspberry Pi OS 32-bit Lite to an SD card (2GB minimum, 4GB+ recommended).
2. Boot your RPi and login with the default credentials: `pi / raspberry`
3. Connect the RPi to your home WiFi network: `sudo raspi-config`
4. Enable and start SSH on the RPi: `sudo systemctl enable ssh; sudo systemctl start ssh`
5. Execute `ifconfig` on your RPi to obtain your WiFi (wlan0) network IP and connect to it via an SSH client.
6. Once connected via SSH, install the latest Raspberry Pi OS upgrades: `sudo apt update; sudo apt full-upgrade`
7. Install OpenVPN: `sudo apt-get install openvpn`
8. Embed all certificates and keys into your OpenVPN config file:
* Disable the explicit certificate and key paths by starting the lines with a #
* Change the tls-auth settings:
<br />`key-direction 1`<br/>
`tls-auth 1`<br/>
* Paste your client keys and certificates.<br/>
![](https://github.com/johngrobler/vintage/blob/main/wiki-images/openvpn-client.conf.png)
9. Create a blank OpenVPN client config file: `sudo touch /etc/openvpn/client.conf; sudo chmod 777 /etc/openvpn/client.conf`
10. Paste the content of your OpenVPN client config file into /etc/openvpn/client.conf (using WinSCP for example).
11. Test the OpenVPN connection: `sudo openvpn /etc/openvpn/client.conf`
12. If the VPN connected successfully, install it as a service: `sudo openvpn --config /etc/openvpn/client.conf --daemon`
<br/>(the VPN will now auto connect on Raspberry Pi startup).
13. Install the bridge utilities package: `sudo apt-get install bridge-utils`
14. Create a script to auto-start the bridge on boot: `sudo nano /etc/openvpn/bridge.sh`<br/>
`#!/bin/sh`<br/>
`sleep 20`<br/>
`sudo ifconfig tap0`<br/>
`sudo ifconfig br0 down`<br/>
`sudo brctl delbr br0`<br/>
`sudo brctl addbr br0`<br/>
`sudo brctl addif br0 eth0`<br/>
`sudo brctl addif br0 tap0`<br/>
`sudo ifconfig br0 up`<br/>
`sudo brctl show`<br/>
15. Set the new script as executable: `sudo chmod +x /etc/openvpn/bridge.sh`
16. Update the rc.local file to autorun the bridge script: `sudo nano /etc/rc.local`
<br/>Add the following line above exit 0 to execute on startup:
<br/>`/etc/openvpn/bridge.sh`
17. Restart the Raspberry Pi - the Ethernet port should now be bridged with the VPN!