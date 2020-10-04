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
<br />`key-direction 1`<br />
`tls-auth 1`<br />
* 
9. Create a blank OpenVPN client config file: `sudo touch /etc/openvpn/client.conf; sudo chmod 775 /etc/openvpn/client.conf`
10. Paste the content of your OpenVPN client config file into /etc/openvpn/client.conf (using WinSCP for example).
11. 