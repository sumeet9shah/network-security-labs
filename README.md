# Network Security Labs

Practical labs on network scanning and packet analysis. Each lab has the commands I ran, screenshots of the results and what I took from them.

All labs run in an isolated VirtualBox host only network against intentionally vulnerable machines. They are for learning only.

## Labs

1. [Lab 01: Nmap TCP scans seen in Wireshark](labs/01-nmap-wireshark-tcp-analysis/README.md). Compares a full connect scan (`-sT`) with a SYN scan (`-sS`) at packet level.
2. [Lab 02: HTTP traffic and exposed credentials](labs/02-nmap-wireshark-http-analysis/README.md). Captures plain HTTP traffic to DVWA and shows a login password in clear text.

## Lab environment

| Role | Machine | IP |
|---|---|---|
| Attacker | Kali Linux | 192.168.56.101 |
| Target | Metasploitable 2 (runs DVWA and TWiki) | 192.168.56.102 |
| Network | VirtualBox host only | 192.168.56.0/24 |

## What the labs cover

* Host discovery and port scanning with Nmap
* Reading TCP handshakes and resets in Wireshark
* The difference between a full connect scan and a SYN scan
* HTTP requests, responses and following a TCP stream
* Why login data over plain HTTP is a problem, and how to fix it

## Tools

Nmap, Wireshark, Kali Linux, Metasploitable 2, DVWA
