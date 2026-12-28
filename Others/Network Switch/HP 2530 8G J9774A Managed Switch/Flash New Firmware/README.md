# Flash Firmware

The HP/Aruba 2530-8G PoE+ (J9774A) uses the YA firmware branch (AOS-Switch / AOS-S), with 16.11.x as the active Long-Support Release (LSR) train. Official downloads live on the HPE Networking Support Portal (and documentation/manuals on the HPE Aruba Networking 2530 Switch Series Product Support page).

<h2>Steps</h2>
<ul>
  <li>
    Method 1: Use the Modern Web UI
      <ol>
        <li>Return to the Modern Web UI: Refresh the page or navigate back to the switch's IP address.</li>
        <li>Expand Configurations: Look at the bottom of the dark gray sidebar on the left and click Configurations (right below Security).</li>
        <li>Click Configuration Management / Backup: Open the submenu item that appears underneath Configurations.</li>
        <img width="1615" height="672" alt="Screenshot 2026-11-19 174328" src="https://github.com/user-attachments/assets/e4dadd3c-022d-4adb-8075-55a747b09a9a"/>
      </ol>
  </li>
  <li>
    Method 2: Export via CLI 
    <p>If the web interface refuses to download the file, connect to the switch via SSH or a console cable (using PuTTY, Tera Term, or Terminal):</p>
      <ol>
        <li>Turn off page breaks: <pre><code>no page</code></pre></li>
        <li>Display the full configuration: <pre><code>show running-config</code></pre></li>
        <li>Save the text: Highlight everything from <pre><code>; J9774A Configuration Editor;</code></pre> down to the last line, copy it, and paste it into Notepad or any text editor. Save the file as <pre><code>switch-config.cfg</code></pre></li>
      </ol>
  </li>
</ul>

<h2>References</h2>
<ul>
  <li>https://www.reddit.com/r/ArubaNetworks/comments/1s0ik2d/hp_25308gpoep_switch_j9774a_firmware_ya16110020/</li>
  <li>https://support.hpe.com/connect/s/product?language=en_US&kmpmoid=5333803&tab=manuals</li>
  <li>https://community.hpe.com/t5/hpe-aruba-networking-provision/hp-2530-24-poe-j9779a-update-firmware-guide-needed/td-p/7145395</li>
  <li>https://networkingsupport.hpe.com/</li>
  <li>https://www.securewirelessworks.com.au/J9774A.php</li>
  <li>https://community.spiceworks.com/t/hp-2530-image-firmware-update/793481</li>
  <li>https://community.networking.hpe.com/discussion/aruba-2530-8g-poe-switch-manager-password-issues</li>
</ul>
