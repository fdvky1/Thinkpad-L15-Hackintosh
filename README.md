# ThinkPad L15 Gen 1 AMD Hackintosh

## 📝 Specifications

| Component             | Detail                  |
|-----------------------|-------------------------|
| **CPU**               | Ryzen 5 Pro 4650U       |
| **GPU**               | Vega 7                  |
| **RAM**               | 12GB                    |
| **Audio Codec**       | ALC257                  |
| **Ethernet Card**     | RTL811                  |
| **Wifi/BT Card**      | Intel AX200             |
| **OpenCore Version**  | 1.0.6                   |
| **Device**            | Thinkpad L15 Gen 1 AMD  |


## Only tested with MacOS Sequoia
![Fastfetch](./.docs/screenshoots/Screenshot%202025-12-21%20at%2020.33.00.png "a title")

<details>
<summary>✅ What's Working</summary>

- **Wifi**
- **Bluetooth**
- **Fan Control**: Full YogaSMC EC Access.
- **Battery Status**
- **Camera**
- **IGPU**
- *...and more!*

</details>

<details>
<summary>❌ Known Issues</summary>

- **Airdrop**: Not functioning due to Intel cards not being native, works only on Broadcom cards.
- **Chromium-based Browser**: For the browsers you can disable <code>GPU Rasterisation</code> inside <code>chrome://flags</code> as a workaround or just use Safari. [For More Information](https://chefkiss.dev/applehax/nootedred/)
- **Discord Screensharing**: Can be fixed by [AMDHelper](https://github.com/alvindimas05/AMDHelper)

</details>

<details>
<summary>🛠️ Post Install (Recommended)</summary>

After installing macOS, it's recommended to adjust certain settings for optimal performance:

- **iGPU Memory**: Increase the iGPU memory allocation in your BIOS settings to at least 1GB. For better performance with demanding applications, consider setting it to 2GB.
- **OCLP Patch**: Fix AirportItlwm to work with Intel WiFi card, use [this guide](https://github.com/randomappleboi/Native-Wifi-for-Hackintoshes-with-Intel-Wireless-cards-on-macOS-sequoia?tab=readme-ov-file).
- **YogaSMC app**: Get more control over your system, Fan Control, Backlight, 

</details>


<summary>⚙️ BIOS Settings (Mandatory)</summary>

To ensure your Hackintosh functions correctly, configure the following mandatory BIOS settings:

**Config Tab:**
- Display
  - Boot Display Device -> Thinkpad LCD
  - Shared Display Priority -> HDMI
  - Boot Time Extension -> Disabled

**Security Tab:**
- Memory Protection -> Execution Prevention -> On
- Secure Boot -> Off

**Startup Tab:**
- UEFI/Legacy Boot -> UEFI Only

These settings are crucial for the proper operation of your Hackintosh system.

</details>

## Credits

- **[Apple](https://github.com/apple)**: For macOS.
- **[Dortania Guide](https://dortania.github.io/getting-started/)**: For their invaluable detailed OpenCore guide.
- **[acidanthera](https://github.com/acidanthera)**: For their OpenCore bootloader and essential kexts that make running macOS on X86 possible.
- **[Collin8000](https://github.com/Collin8000)**: For their Hackintosh T14 EFI 
