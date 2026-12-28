# Flash Firmware

The HP/Aruba 2530-8G PoE+ (J9774A) uses the YA firmware branch (AOS-Switch / AOS-S), with 16.11.x as the active Long-Support Release (LSR) train. Official downloads can be found on the <a href="https://networkingsupport.hpe.com/"> HPE Networking Support Portal</a> and documentation/manuals on the <a href="https://support.hpe.com/connect/s/product?language=en_US&kmpmoid=5333803&tab=manuals">HPE Aruba Networking 2530 Switch Series Product Support page</a>).

<h2>Steps</h2>
<ol>
  <li>
    Back up first: Export/save your running and startup configs before touching firmware
      <img width="1615" height="672" alt="Screenshot 2026-11-19 174328" src="https://github.com/user-attachments/assets/e4dadd3c-022d-4adb-8075-55a747b09a9a"/>
  </li>
  <li>
    In the HPE Networking Support Portal, type your network switch model (In my case, it's the J9774a)
      <img width="961" height="163" alt="image" src="https://github.com/user-attachments/assets/d4ffc38c-a1ec-48e4-920d-1f0941015845" />
      <img width="1722" height="902" alt="image" src="https://github.com/user-attachments/assets/ead442b0-697c-4fd1-ab4d-36edb6cd4c3b" />
  </li>
  <li>
    Download the <code>.swi</code> image that you wish to flash
      <img width="1087" height="289" alt="image" src="https://github.com/user-attachments/assets/3b156e1f-97d7-4714-96ed-ca91e5325bdb" />
  </li>
  <li>
    Go to Systems > Firmware Update, upload the <code>.swi</code> file. And choose between the Primary or Secondary Image on which one you'd want to update/delete the firmware
      <img width="1617" height="521" alt="image" src="https://github.com/user-attachments/assets/68d7d90c-e6e9-430a-949e-063258ceab77" / 
  </li>
  <li>
    It will then ask if you'd want to update the selected Image, click Yes
    <img width="591" height="200" alt="image" src="https://github.com/user-attachments/assets/c183ad4f-bed7-4498-9761-f31156564ed3" />
  </li>
  <li>The firmware then will be flash onto the switch, and once done you may need to reboot it</li>
  <li>
    After rebooting, head to System > Status and verify in Software Versions if it was successfully updated
      <img width="942" height="886" alt="Screenshot 2026-12-28 193533" src="https://github.com/user-attachments/assets/eda86a6e-7a11-44ac-9812-991b76ccda64" />
  </li>
<ol>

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
