# IPX over OpenVPN

1. Follow the [Easy Windiows Guide](https://community.openvpn.net/openvpn/wiki/Easy_Windows_Guide) to prepare the OpenVPN server and client configurations.
2. Update the server configuration to switch from dev tun to dev tap and enable client-to-client.
3. Update the client configurations to also switch from dev tun to dev tap.
4. Make sure that both the server and client computers are configured with the correct date and time values and timezone.