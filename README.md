# 🦈 Network Traffic Analysis using Wireshark

A cybersecurity project demonstrating packet capture, protocol analysis, and network traffic inspection using Wireshark. This project captures live network traffic, analyzes HTTP, DNS, and TCP packets, studies the TCP three-way handshake, and explains the importance of encrypted communication.

---

## 🎯 Objective

- Capture live network traffic using Wireshark.
- Analyze HTTP, DNS, and TCP packets.
- Observe the TCP three-way handshake.
- Understand the security risks of unencrypted HTTP communication.
- Document findings with screenshots and analysis.

---

## 🛠 Tools Used

- Wireshark 4.x
- macOS
- Local Wi-Fi Network
- HTTP
- DNS
- TCP

---

## 📁 Project Structure

```
OIBSIP_Wireshark-Network-Traffic-Analysis_Cybersecurity
│
├── captures
│   └── wireshark_capture.pcap
│
├── images
│   ├── live_capture.png
│   ├── http_filter.png
│   ├── dns_filter.png
│   ├── tcp_filter.png
│   └── tcp_handshake.png
│
├── report
│   └── traffic_analysis_report.md
│
├── README.md
└── .gitignore
```

---

## Installation

1. Download Wireshark from https://www.wireshark.org
2. Install the application.
3. On macOS, install ChmodBPF when prompted to allow packet capturing.
4. Launch Wireshark.
5. Select the active network interface.
6. Capture traffic for approximately two minutes.

---

## Display Filters Used

```
http
dns
tcp
tcp.flags.syn == 1
```

---

## Security Observation

The captured traffic contained DNS requests, TCP connections, and HTTP packets. HTTP traffic exposes request information in plaintext, allowing attackers on the same network to inspect transmitted data. HTTPS protects communication by encrypting traffic with TLS, preventing packet sniffing and eavesdropping.

---

## Why HTTP is Dangerous

HTTP sends data without encryption.

An attacker can easily view:

- URLs
- Headers
- Cookies
- Login information
- Sensitive transmitted data

This makes HTTP vulnerable to packet sniffing and Man-in-the-Middle attacks.

---

## Why HTTPS is Secure

HTTPS encrypts communication using TLS.

Benefits include:

- Data confidentiality
- Data integrity
- Server authentication
- Protection against eavesdropping
- Protection against Man-in-the-Middle attacks

---

# 📖 Glossary

### Packet
A small unit of data transmitted across a network.

### Protocol
A set of rules that defines how devices communicate.

### Port
A logical communication endpoint used by network services.

### Payload
The actual information carried inside a packet.

### TCP Three-Way Handshake
A connection establishment process consisting of SYN, SYN-ACK, and ACK packets before data transmission begins.

---

## Conclusion

This project demonstrates practical packet capture and protocol analysis using Wireshark. Network traffic inspection helps identify communication patterns, troubleshoot connectivity issues, and understand cybersecurity risks associated with unencrypted protocols.

---

## Author

Chetana Ingle

---
