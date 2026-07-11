# Network Traffic Analysis Report

## Introduction

This report summarizes the analysis of live network traffic captured using Wireshark. Multiple protocols including HTTP, DNS, and TCP were examined to understand how network communication occurs and how packet analysis contributes to cybersecurity investigations.

---

# HTTP Analysis

Filter Used:

```
http
```

### Observation

HTTP GET requests and HTTP 200 OK responses were successfully captured.

Visible information included:

- Request URL
- Host header
- User-Agent
- HTTP Method
- Response Status

### Security Analysis

HTTP traffic is transmitted in plaintext, allowing attackers to inspect sensitive information if intercepted. This highlights the importance of using HTTPS for secure communication.

---

# DNS Analysis

Filter Used:

```
dns
```

### Observation

Captured DNS traffic included:

- Standard DNS Queries
- DNS Responses
- Domain Name Resolution

Examples included Google-related domain lookups and other web services accessed during browsing.

### Security Analysis

DNS is responsible for translating domain names into IP addresses. Monitoring DNS traffic helps identify suspicious domain requests and malware communication.

---

# TCP Analysis

Filter Used:

```
tcp
```

### Observation

Multiple TCP sessions were captured, including SYN packets, acknowledgements, and encrypted TLS traffic over port 443.

---

# TCP Three-Way Handshake

Observed sequence:

1. SYN
2. SYN-ACK
3. ACK

This process establishes a reliable TCP connection before any application data is exchanged.

---

# Packet Capture Summary

Captured protocols included:

- HTTP
- DNS
- TCP
- TLS

The packet capture demonstrated normal web browsing activity over both encrypted and unencrypted protocols.

---

# Key Findings

- DNS requests resolved website names to IP addresses.
- HTTP requests exposed readable request information.
- HTTPS traffic remained encrypted.
- TCP ensured reliable communication through the three-way handshake.
- Packet analysis provides valuable insight for troubleshooting and cybersecurity investigations.

---

# Conclusion

Wireshark is an essential network analysis tool for monitoring traffic, investigating security incidents, understanding protocol behavior, and identifying insecure communication. The captured traffic demonstrated both encrypted and unencrypted communications, reinforcing the importance of secure network practices.
