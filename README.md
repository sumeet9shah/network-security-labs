# Network Security Labs Portfolio

Hands-on labs on practical network security, covering network scanning and packet-level analysis. All labs run in an isolated VirtualBox network against intentionally vulnerable targets, for learning only.

## Labs

- 🔍 [Lab 01 - Nmap TCP Scan Analysis using Wireshark](labs/01-nmap-wireshark-tcp-analysis/README.md)
- 🌐 [Lab 02 - HTTP Traffic Analysis and Credential Exposure using Wireshark](labs/02-nmap-wireshark-http-analysis/README.md)

## Lab Environment

- Attacker: Kali Linux (192.168.56.101)
- Target: Metasploitable 2 (192.168.56.102)
- Network: VirtualBox Host-Only (192.168.56.0/24)

## Skills Demonstrated

- Network scanning using Nmap
- Packet analysis using Wireshark
- Understanding TCP/IP behavior and the differences between full and half-open scans
- HTTP request and response analysis and TCP stream reconstruction
- Identifying plaintext credential exposure

## Tools Used

- Nmap
- Wireshark
- Kali Linux
- DVWA