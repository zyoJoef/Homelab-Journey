To get your internet working again on the new subnet, plug your ISP modem into Port 1 (`ether1`) and make sure your DHCP Server, IP Pool, and NAT rule match your new IP address.

## 1. Plug in Your Internet Cable

* Connect the Ethernet cable from your ISP modem/ONT into Port 1 (`ether1`) on the hAP ac2.
* Keep your PC plugged into Port 2, 3, or 4 (or connect via Wi-Fi).

## 2. Verify Your New Subnet Settings in Winbox

Since you changed the router's LAN IP and network, check these four spots to make sure nothing is still pointing to the old `192.168.88.x` range:

1. **IP > Addresses:**
   * Confirm your bridge interface has your new IP with the `/24` prefix (e.g., `192.168.10.1/24`).
2. **IP > Pool:**
   * Update `default-dhcp` so the **Addresses** range matches your new subnet (e.g., `192.168.10.10-192.168.10.254`).
3. **IP > DHCP Server > Networks:**
   * Double-click your network entry and verify **Address** (e.g., `192.168.10.0/24`), **Gateway** (e.g., `192.168.10.1`), and **DNS Servers** (`192.168.10.1` or `8.8.8.8`, `1.1.1.1`).
4. **IP > Firewall > NAT:**
   * Make sure the default masquerade rule is enabled and has **Out. Interface List** set to `WAN` (or **Out. Interface** set to `ether1`) with no old **Src. Address** restriction blocking your new subnet.

## 3. Check WAN (ether1) & Renew Your PC's IP

* Go to **IP > DHCP Client** in Winbox and check that `ether1` shows a `bound` status with a valid IP from your ISP modem. (If your ISP uses PPPoE instead, check **PPP** to make sure your PPPoE client is connected).
* On your PC, unplug and replug the Ethernet cable (or turn Wi-Fi off and back on) so your computer grabs a fresh IP address and gateway in your new range.
