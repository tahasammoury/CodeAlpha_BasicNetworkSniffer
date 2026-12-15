# 🔍 Basic Network Packet Sniffer (Python)

![Python](https://img.shields.io/badge/Python-3.x-3776AB?logo=python&logoColor=white)
![Dependencies](https://img.shields.io/badge/Dependencies-Standard%20Library%20Only-2EA44F)
![Platform](https://img.shields.io/badge/Platform-Linux%20(AF__PACKET)-FCC624?logo=linux&logoColor=black)
![Focus](https://img.shields.io/badge/Domain-Cybersecurity%20%2F%20Networking-DC3545)

A lightweight **Python 3 network packet sniffer** built from scratch using **raw sockets (`AF_PACKET`)** and binary unpacking (`struct`) with zero third-party dependencies — developed as part of the **CodeAlpha Cyber Security Internship (Task 1)**.

---

## Demo Screenshot

![Packet Sniffer Terminal Output](screenshot.png)

---

## Features

- **Zero External Dependencies:** Built purely with Python's standard library (`socket`, `struct`)
- **Layer 2 (Ethernet Frame) Decoding:** Extracts destination & source MAC addresses and EtherType protocol
- **Layer 3 (IPv4 Packet) Decoding:** Extracts IP version, header length (IHL), TTL, transport protocol ID, source IP, and destination IP
- **Layer 4 Protocol Inspection:**
  - **TCP (`proto == 6`):** Source/destination ports, sequence & acknowledgment numbers, and all 6 control flags (`URG`, `ACK`, `PSH`, `RST`, `SYN`, `FIN`)
  - **UDP (`proto == 17`):** Source/destination ports and datagram length
  - **ICMP (`proto == 1`):** Type, code, and checksum

---

## How It Works

```text
Raw Socket (AF_PACKET, SOCK_RAW)
   └──► ethernet_frame()  ──► MAC addresses + EtherType (0x0800 -> IPv4)
           └──► ipv4_packet()  ──► Version, IHL, TTL, Source/Target IP, Protocol
                   ├──► proto 1  ──► icmp_packet() (Type, Code, Checksum)
                   ├──► proto 6  ──► tcp_segment() (Ports, Seq/Ack, URG/ACK/PSH/RST/SYN/FIN)
                   └──► proto 17 ──► udp_segment() (Ports, Length)
```

---

## Prerequisites

- **Linux** OS (uses Linux `socket.AF_PACKET` raw sockets; works on native Linux, Kali/Ubuntu VMs, or WSL2)
- **Python 3**
- **Root / `sudo` privileges** (required by the kernel to open raw packet sockets)

---

## Getting Started

1. **Clone the repository**
   ```bash
   git clone https://github.com/tahasammoury/CodeAlpha_BasicNetworkSniffer.git
   cd CodeAlpha_BasicNetworkSniffer
   ```

2. **Run the sniffer with root privileges**
   ```bash
   sudo python3 sniffer.py
   ```

3. **Generate sample traffic in another terminal**
   ```bash
   ping -c 4 google.com
   ```

Press `Ctrl+C` at any time to stop capturing.

---

## Example Output

```text
Ethernet Frame:
Destination: AA:BB:CC:DD:EE:FF Source: 11:22:33:44:55:66 Protocol: 8

IPv4 Packet:
Version: 4 Header Length: 20 TTL: 64
Protocol: 6 Source: 192.168.1.5 Target: 142.250.190.78

TCP Segment:
Source Port: 52314 Destination Port: 443
Sequence: 184920112 Acknowledgment: 948271004
Flags:
URG: 0 ACK: 1 PSH: 1
RST: 0 SYN: 0 FIN: 0
```

---

## Disclaimer

This tool is built for **educational purposes and authorized network diagnostics only**. Only capture traffic on networks you own or have explicit permission to monitor.

---

## Author

**Taha Sammoury** — Cybersecurity Student
