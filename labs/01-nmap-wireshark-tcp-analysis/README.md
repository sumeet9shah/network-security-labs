# Lab 01: Nmap TCP Scans Seen in Wireshark

## Goal

Run two Nmap scan types, a TCP connect scan (`-sT`) and a SYN scan (`-sS`), and look at the packets each one sends in Wireshark.

## Setup

* **Attacker:** Kali Linux, 192.168.56.101
* **Target:** Metasploitable 2, 192.168.56.102
* **Network:** VirtualBox host only, 192.168.56.0/24
* **Tools:** Nmap, Wireshark

## 1. Check the network

Find the attacker's IP and interface:

```bash
ip a
```

The attacker has 192.168.56.101 on `eth1`, which is the host only interface.

Check that the target answers:

```bash
ping 192.168.56.102
```

The target replied. Ping uses ICMP, not TCP, so this only shows the machine is reachable. It says nothing about open ports.

## 2. Find hosts

```bash
nmap -sT -p 80,443 192.168.56.0/24
```

Nmap found four live hosts: 192.168.56.1, .100, .101 and .102. Port 80 was open on 192.168.56.102.

## 3. TCP connect scan (`-sT`)

```bash
nmap -sT 192.168.56.102
```

Nmap lists many open ports, including FTP (21), SSH (22) and HTTP (80).

![Nmap -sT output](Screenshots/nmap-sT-output.png)

In Wireshark I used the display filter `tcp.port == 80` and saw this for the open port:

1. SYN from Kali to the target
2. SYN/ACK from the target
3. ACK from Kali, so the handshake is complete
4. RST from Kali, which closes the connection straight away

![TCP handshake during -sT](Screenshots/sT-handshake.png)

The full three way handshake happens. This is because `-sT` asks the operating system to open a normal connection with the `connect()` call, and Nmap then closes it. Since the connection is fully opened, the service on the target can see it and may log it.

## 4. SYN scan (`-sS`)

```bash
sudo nmap -sS 192.168.56.102
```

This needs `sudo` because Nmap builds the raw packets itself instead of using the operating system's connect call. The open ports were the same as in the connect scan.

![Nmap -sS output](Screenshots/nmap-sS-output.png)

With the same filter, the packets for port 80 were:

1. SYN from Kali to the target
2. SYN/ACK from the target, which shows the port is open
3. RST from Kali

![Half open SYN scan](Screenshots/sS-half-open.png)

Kali never sends the final ACK, so the handshake is never completed. That is why this is called a half open scan. Nmap already knows the port is open from the SYN/ACK, and the RST tells the target to drop the connection before it is set up.

## Comparison

| | `-sT` connect scan | `-sS` SYN scan |
|---|---|---|
| Handshake | Completed (SYN, SYN/ACK, ACK) | Not completed (SYN, SYN/ACK) |
| How it ends | RST after the ACK | RST instead of the ACK |
| Needs root | No | Yes |
| Seen by the target service | Yes, a real connection is opened | Usually not, the connection never reaches the application |
| Seen by an IDS or firewall | Yes | Yes, many SYNs to many ports is a well known scan pattern |
| Speed | Slower | Faster, fewer packets per port |

## Problems I ran into

* At first I captured on `eth0` instead of `eth1` and saw none of the scan traffic.
* Some packets were missing at first because of the display filter I chose (`tcp.port` versus `ip.addr`).

## What I learned

* A TCP connection is set up with SYN, SYN/ACK and ACK.
* `-sT` completes the handshake, `-sS` stops after the SYN/ACK.
* Both scans end with a RST from the scanner. The difference is whether the ACK is sent first.
* Looking at the packets made the difference between the two scans much clearer than the Nmap output alone.

## Why this matters

SYN scans are the default Nmap scan when it runs as root, and they are common in penetration tests because they are fast and do not create application level connections. They are not invisible, though. Firewalls and intrusion detection systems can spot many half open connections from one source across many ports. For a defender, a burst of SYNs followed by RSTs from one address is a typical sign of a port scan.
