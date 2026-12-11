# Network Traffic Analysis & Anomaly Detection

## Overview
Packet-level network traffic investigation using **Wireshark** and **tcpdump** to establish normal traffic baselines and detect reconnaissance scans, ARP spoofing, and suspicious outbound connections.

## Tools & Protocols Analyzed
* **Tools:** Wireshark, tcpdump, Nmap
* **Protocols:** TCP/IP, ARP, DNS, HTTP/HTTPS, ICMP

## Threat Hunting & Wireshark Display Filters
* **SYN Port Scan Detection:**
  ```text
  tcp.flags.syn == 1 and tcp.flags.ack == 0 and tcp.window_size <= 1024
