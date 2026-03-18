#  CodeAlpha_BasicNetworkSniffer
 # Basic Network Packet Sniffer (Python)

## Overview

This project is a **Python-based network packet sniffer** developed as part of the **CodeAlpha Cyber Security Internship – Task 1**.

The program captures raw network packets from the network interface and analyzes their structure. It extracts information from Ethernet frames and IPv4 packets and identifies common transport protocols such as TCP, UDP, and ICMP.

This project helps demonstrate how network traffic flows and how packets can be analyzed at a low level.

---

## Features

* Capture raw network packets from the network interface
* Parse **Ethernet frames**
* Extract **IPv4 packet information**
* Identify protocols:

  * TCP
  * UDP
  * ICMP
* Display source and destination addresses
* Show packet structure for learning and analysis

---

## Technologies Used

* Python 3
* `socket` module (raw sockets)
* `struct` module for packet parsing

---

## How It Works

The packet sniffer works by creating a **raw socket** that listens to network traffic.

Steps performed by the program:

1. Capture raw packet data from the network interface
2. Decode the Ethernet frame header
3. Extract IPv4 packet information
4. Identify the protocol (TCP, UDP, ICMP)
5. Display packet details in the terminal

---

## How to Run

Clone the repository:

```bash
git clone https://github.com/YOUR_USERNAME/CodeAlpha_BasicNetworkSniffer.git
cd CodeAlpha_BasicNetworkSniffer
```

Run the program with root privileges:

```bash
sudo python3 sniffer.py
```

Generate network traffic for testing:

```bash
ping google.com
```

The program will start displaying captured packet information.

---

## Example Output

```
Ethernet Frame:
Destination: AA:BB:CC:DD:EE:FF
Source: 11:22:33:44:55:66
Protocol: 8

IPv4 Packet:
Version: 4
TTL: 64
Source: 192.168.1.5
Target: 142.250.190.78

TCP Segment:
Source Port: 52314
Destination Port: 443
```

---
## Demo

![alt text](screenshot.png)
## Learning Outcomes

Through this project I learned:

* How packet sniffers work
* Structure of Ethernet and IPv4 packets
* TCP/UDP/ICMP protocol basics
* Using Python for low-level network analysis

---

## Author

Taha Sammoury
Cybersecurity Student
