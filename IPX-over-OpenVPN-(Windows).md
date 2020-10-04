### Environment:
* **Server:** Windows Server 2019 Standard, OpenVPN 2.4.9 (x64)
* **Clients:** Windows XP Service Pack 3, OpenVPN 2.3.18 (x86)

### Configuration Steps:
1. Follow the [Easy Windows Guide](https://community.openvpn.net/openvpn/wiki/Easy_Windows_Guide) to prepare the OpenVPN server and client configurations.
2. Change the server configuration file to switch from dev tun to dev tap and enable client-to-client.
3. Change the client configurations to also switch from dev tun to dev tap.
4. Make sure that both the server and client computers are configured with the correct date and time values and timezone.
5. Use the OpenVPN GUI on the server and clients to connect and troubleshoot any connection issues that may occur:

![](https://github.com/johngrobler/vintage/blob/main/wiki-images/openvpn-gui.png)

6. Some games may require that the LAN and OpenVPN interfaces are bridged on the client computers:

![](https://github.com/johngrobler/vintage/blob/main/wiki-images/openvpn-xp-bridge.png)