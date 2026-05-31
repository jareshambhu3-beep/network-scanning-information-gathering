# Network Scanning & Information Gathering using Nmap

## Project Overview

This project demonstrates network scanning and information gathering using Nmap. The objective is to discover active hosts, identify open ports, detect running services, and gather operating system information from a target system.

Network scanning is one of the first steps in cybersecurity assessment and helps security professionals understand network configurations, exposed services, and potential security risks.

---

## Objective

- Discover live hosts on the network
- Identify open TCP ports
- Detect running network services
- Gather operating system information
- Understand basic network reconnaissance techniques using Nmap

---

## Tools Used

- Nmap 7.99
- Windows Command Prompt
- Windows 11 Operating System

---

## Network Information

| Parameter | Value |
|------------|------------|
| Target IP Address | 10.190.86.242 |
| Network Range | 10.190.86.0/24 |
| Operating System | Windows 11 |
| Scan Tool | Nmap |

---

## Commands Executed

### 1. Host Discovery Scan

```bash
nmap -sn 10.190.86.0/24
```

Purpose:
- Discover active hosts within the network range.

---

### 2. Service Version Detection

```bash
nmap -sV 10.190.86.242
```

Purpose:
- Identify open ports and running services.

---

### 3. Operating System Detection

```bash
nmap -O 10.190.86.242
```

Purpose:
- Detect the operating system of the target host.

---

## Scan Results

### Host Discovery Result

The network scan detected one active host within the specified network range.

Result:

```text
256 IP addresses scanned
1 host up
```

---

### Open Ports Identified

| Port | Protocol | Service |
|--------|--------|--------|
| 135 | TCP | MSRPC |
| 139 | TCP | NetBIOS-SSN |
| 445 | TCP | Microsoft-DS |

---

### Service Detection Results

- Microsoft Windows RPC service detected on port 135.
- NetBIOS Session Service detected on port 139.
- Microsoft Directory Services detected on port 445.

---

### Operating System Detection

Detected Operating System:

```text
Microsoft Windows 11
Version 24H2 – 25H2
```

Device Type:

```text
General Purpose Computer
```

Network Distance:

```text
0 Hops
```

---

## Observations

- The target host was successfully identified as active.
- Three TCP ports were found open during the scan.
- Microsoft networking services were detected on the system.
- Nmap successfully identified the operating system as Microsoft Windows 11.
- The scan demonstrates how information gathering can reveal network services and system details.

---

## Concepts Learned

- Network Mapping
- TCP/IP Fundamentals
- Host Discovery Techniques
- Port Scanning
- Service Enumeration
- Operating System Fingerprinting
- Information Gathering using Nmap

---

## Conclusion

This project successfully demonstrated network scanning and information gathering using Nmap. The scan identified active hosts, open ports, running services, and operating system details of the target machine. The exercise provided practical experience in network reconnaissance techniques and improved understanding of how security professionals analyze network environments.

---

## Screenshots

Include the following screenshots inside the screenshots folder:

1. ipconfig Output
2. Host Discovery Scan
3. Service Detection Scan
4. Operating System Detection Scan
