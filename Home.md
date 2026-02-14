# Welcome to Project Wiki

## Hardware Requirements

### Required Components
1. **ESP32 Development Board**
   - Recommended: ESP32-WROOM-32 or ESP32-S3 (more RAM)
   - Alternative: ESP32-S2 or ESP32-C3 (RISC-V variant)

### Board Compatibility
| Board Model | RAM | Flash | Recommended |
|-------------|-----|-------|-------------|
| ESP32-WROOM-32 | 520KB | 4MB | ✓✓✓ |
| ESP32-S2 | 320KB | 4MB | ✓ |
| ESP32-S3 | 512KB + 2MB PSRAM | 8-16MB | ✓✓✓✓ |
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
║     -i: Packet data in hex (space-separated bytes)                               ║
║     -ch: Channel 1-14                                                            ║
║     -pps: Packets per second                                                     ║
║     -m: Max packets or 'non' for unlimited                                       ║
║   list_injectors                List all active packet injectors                 ║
║                                                                                  ║
║ BEACON ATTACK:                                                                   ║
║   beacon -s                   Start beacon spam attack                           ║
║                                                                                  ║
║ DEAUTH ATTACK:                                                                   ║
║   deauth -s <src mac> -t <tgt mac> -c <channel> -p <packets per second>          ║
║                                                                                  ║
║ CAPTIVE PORTAL:                                                                  ║
║   captive_portal <ssid> <pass> <type>                                            ║
║     Types: wifi, google, microsoft, apple, facebook                              ║
║                                                                                  ║
║ FILESYSTEM / SD:                                                                 ║
║   sd_info                      Show SD card information (type/size/usage)        ║
║   sd_ls [opts] [path]          List files (opts: -h human, -r recursive,         ║
║                                 -e <ext> filter by extension)                    ║
║   sd_tree [opts] [path]        Show ASCII tree (opts: -h human, -d <depth>)      ║
║   sd_rm [-r] [-y] <path>       Remove file or directory.                         ║
║                                 -r : recursive delete (requires -y to execute)   ║
║                                 -y : confirm & perform deletes when -r used      ║
║                                                                                  ║
║ MANAGEMENT:                                                                      ║
║   stop                        Stop all attacks/portals/scans                     ║
║   stop -p <name|all>          Stop specific injector or all injectors            ║
║   creds                       Show captured credentials                          ║
║   clear                       Clear all credentials and injectors                ║
║   version / v                 Show firmware version                              ║
║   help / ?                    Show help menu                                     ║
║                                                                                  ║
║ NOTES:                                                                           ║
║   • Use '' for empty password (two single quotes)                                ║
║   • Packet data must be in hex format (e.g., 08 00 27 AA BB CC)                  ║
║   • Injectors names must be 'inject' followed by a number (e.g., inject0)        ║
║   • Sniffer output is a pcapng format                                            ║
║   • Maximum packet size: 2346 bytes                                              ║
║   • sd_ls: use -e <ext> without dot (e.g. -e pcapng). Case-insensitive.          ║
║   • sd_rm -r is dry-run by default; add -y to actually perform deletions.        ║
║                                                                                  ║
╚══════════════════════════════════════════════════════════════════════════════════╝
```

## Python CLI
```python
python serial_terminal.py -p <port>
```

## Planned Features
1. **SAE Attacks**: SAE security analysis
2. **WPA3 Support**: Enhanced security protocol support
2. **Automated Reporting**: Generate PDF reports of findings