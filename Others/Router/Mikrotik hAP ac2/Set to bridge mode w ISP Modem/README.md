To turn the hAP ac2 into a pure bridge (switch + Wi-Fi access point) so your ISP modem handles all IP assignments and routing, disable the DHCP server on the hAP ac2 and add `ether1` to your bridge.
<br><br>
Since you already set the router's management IP to `192.168.100.x/24` (which matches standard `192.168.100.x` ISP modems like Globe or PLDT), you are halfway there!

## Step 1: Turn Off the hAP ac2's DHCP Server

Your ISP modem will act as the only DHCP server. Leaving MikroTik's DHCP server active will cause IP conflicts.

1. Go to **IP > DHCP Server** (on the **DHCP** tab).
2. Select `defconf` and click **Disable** (the red X or pause/disable button. Don't delete it yet just in case, disabling is enough).
3. Go to **IP > DHCP Client** and **Disable** `ether1` (since `ether1` is becoming a bridge port, it shouldn't request its own separate DHCP address).

## Step 2: Add ether1 to the Bridge

By default, `ether1` is isolated as a WAN port. Adding it to the bridge connects it directly to Ports 2–5 and Wi-Fi.

1. Go to **Bridge > Ports**.
2. Click **New (+)**.
3. Set **Interface** to `ether1` and **Bridge** to `bridge`.
4. Click **OK**.
5. (Optional cleanup) Go to **Interfaces > Interface List**, find `ether1` listed as `WAN`, and change its list to `LAN` (or disable that entry) so firewall rules don't treat it differently.

## Step 3: Set a Default Route & DNS (For Router Updates)

So the hAP ac2 itself can still check for RouterOS updates and sync its clock:

1. Go to **IP > Routes** and click **New (+)**:
   * **Dst. Address:** `0.0.0.0/0`
   * **Gateway:** `192.168.100.x` (your ISP modem's IP)
   * Click **OK**.
2. Go to **IP > DNS**:
   * Set **Servers** to `192.168.100.x` (or `8.8.8.8` and `1.1.1.1`).
   * Click **OK**.

## Step 4: Connect Your ISP Modem & Test

1. Plug the Ethernet cable from your ISP modem's LAN port into any port on the hAP ac2 (including Port 1 / `ether1`).
2. Disconnect and reconnect your PC (or toggle Wi-Fi).
3. Check your PC's IP details: it should now receive an IP directly from your ISP modem (e.g., `192.168.100.x`) with `192.168.100.x` as the gateway, and you can still manage your hAP ac2 anytime at `192.168.100.4`.

Note: Make sure `192.168.100.x` is outside your ISP modem's DHCP pool range, or reserve `.4` for the hAP ac2 inside your modem's settings so another device doesn't grab it.
