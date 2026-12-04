# Change IP from 192.168.88.x to Desired IP Address

<p>
  To change the default local network on your <strong>MikroTik CRS210-8G-2S+IN</strong> from <code>192.168.88.x</code> to <code>desired IP Address</code>, 
  you must <strong>connect via MAC Address in WinBox</strong>. If you connect using the IP address, you will lose your connection halfway through the changes.
</p>

  <h2>Step 1: Connect via MAC Address</h2>
  <ol>
    <li>Open WinBox and head to the <strong>Neighbors</strong> tab.</li>
    <li>Click on the <strong>MAC Address</strong> of your CRS210 (not the IP address).</li>
    <li>Log in using <code>admin</code> (by default, the password is blank unless you've changed it).</li>
  </ol>

  <h2>Step 2: Change the Interface IP Address</h2>
  <ol>
    <li>Go to <strong>IP &gt; Addresses</strong> from the left-hand menu.</li>
    <li>Double-click the existing address entry (<code>192.168.88.1/24</code>) assigned to the <code>bridge</code>.</li>
    <li>Edit the <strong>Address</strong> field to <code>Desired IP Address</code>.</li>
    <li>Click <strong>Apply</strong> and then <strong>OK</strong>.</li>
  </ol>

  <h2>Step 3: Update the DHCP Server Network</h2>
  <ol>
    <li>Go to <strong>IP &gt; DHCP Server</strong> and navigate to the <strong>Networks</strong> tab.</li>
    <li>Double-click the existing network entry (<code>192.168.88.0/24</code>).</li>
  </ol>

<section>
  <h2>Step 3: Update the DHCP Server Network</h2>
  <ol>
    <li>Go to <strong>IP &gt; DHCP Server</strong> and navigate to the <strong>Networks</strong> tab.</li>
    <li>Double-click the existing network entry (<code>192.168.88.0/24</code>).</li>
    <li>Change the <strong>Address</strong> field to <code>Desired IP Address</code>.</li>
    <li>Change the <strong>Gateway</strong> field to <code>Desired IP Address</code>.</li>
    <li>Update your <strong>DNS Servers</strong> to <code>Desired IP Address</code> (or your preferred DNS IPs like <code>1.1.1.1</code> / <code>8.8.8.8</code>).</li>
    <li>Click <strong>Apply</strong> and then <strong>OK</strong>.</li>
  </ol>

  <h2>Step 4: Update the DHCP IP Pool</h2>
  <ol>
    <li>Go to <strong>IP &gt; Pool</strong>.</li>
    <li>Double-click the DHCP pool assigned to your local network (usually named <code>dhcp</code> or <code>default-dhcp</code>).</li>
    <li>Update the <strong>Addresses</strong> range to match your new network: <code>Example: 192.168.100.10-192.168.100.254</code> (adjust the start and end values according to your needs).</li>
    <li>Click <strong>Apply</strong> and then <strong>OK</strong>.</li>
  </ol>

  <h2>Step 5: Refresh Your Device Connection</h2>
  <p>Your connected computer will still hold the old <code>192.168.88.x</code> IP lease until it renews.</p>
  <ul>
    <li>Unplug your computer's ethernet cable and plug it back in, or run <code>ipconfig /renew</code> in the command prompt to fetch a new <code>Desired IP Address</code> address immediately.</li>
  </ul>
</section>
