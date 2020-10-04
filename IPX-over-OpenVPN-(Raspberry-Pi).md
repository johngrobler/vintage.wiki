### Environment:
* **Server:** Windows Server 2019 Standard, OpenVPN 2.4.9 (x64)
* **Clients:** Raspberry Pi 3 or 4, Raspberry Pi OS, OpenVPN 2.4.7 (arm)

### Configuration Steps:
1. Download and write the latest Raspberry Pi OS (32-bit) Lite to your blank SD card (minimum 2GB).
2. Boot your RPi and login with the default credentials: `pi / raspberry`
3. Connect the RPi to your home WiFi network: `sudo raspi-config`
4. Enable and start SSH on the RPi: `sudo systemctl enable ssh; sudo systemctl start ssh`
5. Execute `ifconfig` on your RPi to obtain your WiFi (wlan0) network IP and connect to it via an SSH client.
6. 