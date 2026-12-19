# Nmap Scanning – TryHackMe

## 1. Overview

This practical documentation covers network reconnaissance and port scanning techniques using Nmap, based on the TryHackMe Nmap room.

Nmap (Network Mapper) is an open-source network discovery and security auditing tool used to identify live hosts, discover open ports, detect running services, and gather information about target systems.

**Target IP:** `10.49.105.147`  
**Platform:** TryHackMe  
**Tool:** Nmap  
**Assessment Type:** Network Reconnaissance and Port Scanning

## 2. Objectives

- Understand the fundamentals of Nmap.
- Perform host discovery.
- Identify open, closed, and filtered ports.
- Understand TCP and UDP scanning.
- Perform service and version detection.
- Learn operating system detection.
- Explore Nmap Scripting Engine (NSE).
- Save scan results for further analysis.

## 3. Tools Used

- Nmap
- TryHackMe AttackBox
- Linux Terminal

## 4. Practical Commands and Techniques

### 4.1 Basic Nmap Scan

**Command:**

```bash
nmap 10.49.105.147
```

**Purpose:**

Performs a default scan against the target's most common TCP ports to identify accessible services.

### 4.2 Host Discovery

**Command:**

```bash
nmap -sn 10.49.105.147
```

**Purpose:**

Performs host discovery without conducting a port scan. It helps determine whether the target is reachable.

### 4.3 TCP SYN Scan

**Command:**

```bash
nmap -sS 10.49.105.147
```

**Purpose:**

Performs a TCP SYN scan to identify open ports without completing the full TCP handshake.

### 4.4 TCP Connect Scan

**Command:**

```bash
nmap -sT 10.49.105.147
```

**Purpose:**

Uses the operating system's connect system call to establish TCP connections with target ports.

### 4.5 UDP Scan

**Command:**

```bash
sudo nmap -sU 10.49.105.147
```

**Purpose:**

Scans UDP ports to identify accessible UDP services.

### 4.6 Service and Version Detection

**Command:**

```bash
nmap -sV 10.49.105.147
```

**Purpose:**

Attempts to identify services and their version information on discovered ports.

### 4.7 Operating System Detection

**Command:**

```bash
sudo nmap -O 10.49.105.147
```

**Purpose:**

Attempts to identify the target operating system through TCP/IP stack fingerprinting.

### 4.8 Aggressive Scan

**Command:**

```bash
nmap -A 10.49.105.147
```

**Purpose:**

Enables OS detection, service version detection, default script scanning, and traceroute.

### 4.9 Specific Port Scanning

**Command:**

```bash
nmap -p 80,443 10.49.105.147
```

**Purpose:**

Scans specific ports, such as HTTP (80) and HTTPS (443).

### 4.10 Full Port Scan

**Command:**

```bash
nmap -p- 10.49.105.147
```

**Purpose:**

Scans all TCP ports from 1 to 65535 to identify services running on non-standard ports.

### 4.11 Default NSE Script Scanning

**Command:**

```bash
nmap -sC 10.49.105.147
```

**Purpose:**

Executes Nmap's default NSE scripts to gather additional information about discovered services.

### 4.12 Safe NSE Script Scanning

**Command:**

```bash
nmap --script=safe 10.49.105.147
```

**Purpose:**

Runs NSE scripts categorized as safe for additional service and network information gathering.

### 4.13 Vulnerability Script Scanning

**Command:**

```bash
nmap --script=vuln 10.49.105.147
```

**Purpose:**

Runs NSE scripts that check for known vulnerability indicators. Results require manual verification and do not automatically confirm a vulnerability.

### 4.14 Saving Scan Results

**Command:**

```bash
nmap -oN nmap-results.txt 10.49.105.147
```

**Purpose:**

Saves scan output in normal text format for later analysis and documentation.

## 5. Understanding Nmap Port States

| Port State | Meaning |
|---|---|
| Open | An application is accepting connections. |
| Closed | The port is reachable, but no application is listening. |
| Filtered | Packet filtering prevents Nmap from determining the port state. |
| Unfiltered | The port is accessible, but its open or closed state is unknown. |
| Open/Filtered | Nmap cannot determine whether the port is open or filtered. |
| Closed/Filtered | Nmap cannot determine whether the port is closed or filtered. |

## 6. Nmap Scripting Engine (NSE)

Nmap Scripting Engine extends Nmap's functionality through scripts used for service discovery, information gathering, vulnerability checks, and other network assessment activities.

Common script categories include:

- Default
- Safe
- Discovery
- Version
- Vulnerability
- Authentication

NSE scripts help security professionals gather additional information during vulnerability assessments.

## 7. Key Learnings

- Understanding Nmap fundamentals and command-line options.
- Performing host discovery and port scanning.
- Understanding TCP SYN and TCP Connect scans.
- Identifying UDP services.
- Performing service and version detection.
- Learning operating system fingerprinting.
- Using NSE scripts for additional information gathering.
- Saving scan results for reporting and analysis.

## 8. Conclusion

Nmap is an essential tool during the reconnaissance and vulnerability assessment phases of penetration testing. Its different scanning techniques help security professionals identify exposed ports, understand running services, and gather information for further security assessment.

This documentation summarizes the Nmap techniques and commands studied during the TryHackMe Nmap room.

## 9. Disclaimer

This documentation is intended for educational purposes and authorized security testing only. The target IP was used in the TryHackMe lab environment. Never scan systems without appropriate permission.