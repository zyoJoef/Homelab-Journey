If Winbox won't detect the hAP ac2, your computer's firewall/Wi-Fi is likely blocking Layer 2 discovery, or you are plugged into Port 1 (WAN).<br>
Try these quick checks in order before resorting to a hard reset:

## 1. Check Your Physical Connection & PC Adapters

* **Switch to Port 2, 3, or 4:** Port 1 is configured as the WAN/Internet port by default and blocks Winbox discovery and MAC logins.
* **Turn off Wi-Fi and VPNs on your PC:** Windows often tries to send Winbox discovery packets over Wi-Fi or a virtual VPN adapter instead of your Ethernet cable. Disable Wi-Fi temporarily so Ethernet is the only active connection.
* **Temporarily disable your PC Firewall:** Windows Defender Firewall (especially when a connection is marked as a "Public" network) frequently blocks MikroTik's MNDP discovery broadcasts.

## 2. Connect Using the Sticker MAC Address Manually

Even if the router doesn't appear in the Neighbors list, MAC login might still be active:

1. Flip the hAP ac2 over and find the MAC address printed on the bottom label (if there is a range, use the `E01` or LAN MAC, or try adding 1 to the last digit of the WAN/`E01` MAC).
2. Type that MAC address directly into Winbox's **Connect To:** box (e.g., `DC:2C:6E:XX:XX:XX`).
3. Enter your username and password and click **Connect**.

## 3. Force a Static IP (If You Remember the New IP)

If you recall the new IP you assigned to the router (say, `192.168.50.1`), bypass discovery completely:

1. On your PC, set a manual static IP in the same range (e.g., IP: `192.168.50.2`, Subnet Mask: `255.255.255.0`).
2. Type the router's new IP directly into Winbox's **Connect To:** box and hit **Connect**.

## 4. Last Resort: Hard Reset

If Neighbor Discovery and MAC Winbox were both turned off in your config and you don't know the new IP, use the physical reset button method from earlier (hold reset while plugging in power, release as soon as the `USR` light flashes).
Use code with caution.
Would you like me to combine both sections into a single unified README.md file (still keeping every word exact), or leave them as separate blocks?
