# ESP32 WiFi Penetration Testing Framework - Project Wiki

## Project Overview

**ESP32 WiFi Penetration Testing Framework** is a comprehensive, feature-rich toolkit for WiFi security testing, monitoring, and analysis built on the ESP32 platform. Originally developed as "Antifi," this framework enables cybersecurity professionals, network administrators, and researchers to perform authorized security assessments of wireless networks.

## Hardware Requirements

### Required Components
1. **ESP32 Development Board**
   - Recommended: ESP32-WROOM-32 & ESP32-S3 (more RAM)
   - Alternative: ESP32-S2 & ESP32-C3 (RISC-V variant)

### Board Compatibility
| Board Model | RAM | Flash | Recommended |
|-------------|-----|-------|-------------|
| ESP32-WROOM-32 | 520KB | 4MB | ✓✓✓ |
| ESP32-S2 | 320KB | 4MB | ✓ |
| ESP32-S3 | 512KB + 2MB PSRAM | 8-16MB | ✓✓✓ |
| ESP32-C3 | 400KB | 4MB | ✓✓ |

## Installation & Setup

### Step-by-Step Installation

### One-Click Installation: Web Flasher
1. **Connect ESP32** via USB
2. **Open Browser** to: https://espressif.github.io/esptool-js/ or https://esptool.spacehuhn.com/
3. **Click "Connect"** → Select your ESP32
4. **Download Firmware**:  bootloader.bin & Antifi.bin & partitions.bin
5. **Drag & Drop** the `.bin` files into the flasher
6. **Flash Address**: `0x1000` & `0x10000` & `0x8000`
7. **Click "Erase"**
8. **Click "Program"**

## Command Reference

```bash
╔══════════════════════════════════════════════════════════════════════════════════╗
║                               ANTIFI COMMAND HELP                                ║
╠══════════════════════════════════════════════════════════════════════════════════╣
║ SNIFFING:                                                                        ║
║   sniff -c <ch || all>        Sniff WiFi on all channels or specific channel     ║
║                                                                                  ║
║ SCANNING:                                                                        ║
║   scan -t <ap || sta>         Scan for WiFi networks or clients                  ║
║                                                                                  ║
║ PACKET INJECTION:                                                                ║
║   inject<i> -i <hex> -ch <ch> -pps <rate> -m <max|non>                           ║
║     Example: inject0 -i 00 00 00 -ch 6 -pps 100 -m 1000                          ║
║     -i: Packet data in hex (space-separated bytes)                               ║
║     -ch: Channel 1-13                                                            ║
║     -pps: Packets per second                                                     ║
║     -m: Max packets or 'non' for unlimited                                       ║
║   list_injectors                List all active packet injectors                 ║
║                                                                                  ║
║ BEACON ATTACK:                                                                   ║
║   beacon -s                  Start beacon spam attack                            ║
║                                                                                  ║
║ DEAUTH ATTACK:                                                                   ║
║   deauth -s <src mac> -t <tgt mac> -c <channel> -p <packets per second>          ║
║                                                                                  ║
║ CAPTIVE PORTAL:                                                                  ║
║   captive_portal -s <ssid> -p <pass> -t <type> -m <mac> -e <encryption>          ║
║     Types: wifi, google, microsoft, apple, facebook                              ║
║                                                                                  ║
║ MANAGEMENT:                                                                      ║
║   stop                        Stop all attacks/portals/scans                     ║
║   stop -p <name|all>          Stop specific sender or all senders                ║
║   creds                       Show captured credentials                          ║
║   clear                       Clear all credentials and senders                  ║
║   version / v                 Show firmware version                              ║
║   help / ?                    Show help menu                                     ║
║                                                                                  ║
║ NOTES:                                                                           ║
║   • Use '' for empty password (two single quotes)                                ║
║   • Packet data must be in hex format (e.g., 08 00 27 AA BB CC)                  ║
║   • Sender names must be 'send' followed by a number (e.g., send1, send2)        ║
║   • Sniffer output is a pcapng format                                            ║
║   • Maximum packet size: 512 bytes                                               ║
║                                                                                  ║
╚══════════════════════════════════════════════════════════════════════════════════╝
```

## Python CLI
```python
python serial_terminal.py -p <port>
```

## Roadmap & Future Development

### Planned Features
1. **WPA3 Support**: Enhanced security protocol support
2. **Bluetooth Testing**: Add BLE security testing capabilities
3. **Web Interface**: Browser-based control panel
4. **SD Card Logging**: Persistent storage of captures
5. **GPS Integration**: Geotagging of discovered networks
6. **Automated Reporting**: Generate PDF reports of findings

### Version History
- **v1.2** (Current): Basic scanning, sniffing, injection, captive portal
- **v1.3** (Planned): WPA3 support, improved UI
- **v2.0** (Future): Web interface, automated attacks