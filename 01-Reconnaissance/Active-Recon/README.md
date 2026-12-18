# TryHackMe – Active Reconnaissance

## 1. Lab Overview

| Field | Details |
|---|---|
| Platform | TryHackMe |
| Room Name | Active Reconnaissance |
| Category | Cybersecurity |
| Assessment Phase | Active Reconnaissance |
| Environment | TryHackMe AttackBox |
| Difficulty | Beginner |
| Status | Completed |

## 2. Objective

The objective of this practical was to understand and perform active reconnaissance techniques by directly interacting with target systems and network services.

The lab focused on host discovery, network path identification, TCP communication, service interaction and banner grabbing.

## 3. Tools and Technologies Used

| Tool | Purpose |
|---|---|
| Web Browser | Interacting with web services |
| Ping | Testing host availability |
| Traceroute | Discovering network paths |
| Telnet | Establishing TCP connections |
| Netcat | TCP communication and banner grabbing |

## 4. Methodology and Practical Tasks

### Task 1 – Introduction

Reviewed the fundamentals of active reconnaissance and the practical environment.

**Key learning:**
- Understanding active information gathering.
- Learning how direct interaction with target systems helps identify network information.
- Understanding the role of network reconnaissance in penetration testing.

### Task 2 – Web Browser

Explored browser-based interaction with web services.

**Key learning:**
- Understanding HTTP communication.
- Observing how browsers communicate with web servers.
- Learning how web services can be examined during reconnaissance.

### Task 3 – Ping

**Objective:** Test target availability using ICMP Echo Requests.

**Command used:**

```bash
ping -c 10 10.48.144.87
```

**Observations:**
- Successfully sent 10 ICMP Echo Requests.
- Received 10 ICMP Echo Replies.
- Observed packet transmission and reception statistics.
- Examined TTL and round-trip response times.
- Explored the `-s` option for configuring ICMP packet data size.
- Learned that the ICMP header size is 8 bytes.

**Result:**

Successfully verified network connectivity with zero packet loss.

### Task 4 – Traceroute

**Objective:** Identify the network path between the source machine and destination.

**Commands explored:**

```bash
traceroute <target-ip>
```

```bash
traceroute -T <target-ip>
```

**Observations:**
- Explored network hop discovery.
- Understood the role of TTL in packet forwarding.
- Learned how routers respond with ICMP Time Exceeded messages.
- Examined TCP-based traceroute.
- Understood that some intermediate routers may not respond to probes.

**Result:**

Practiced network path discovery and learned how traceroute helps analyze routing paths.

### Task 5 – Telnet

**Objective:** Establish a TCP connection to an HTTP service and retrieve server information.

**Command used:**

```bash
telnet 10.48.144.87 80
```

**HTTP request:**

```http
GET / HTTP/1.1
Host: telnet
```

**Observed response:**

```text
HTTP/1.1 200 OK
Server: Apache/2.4.61 (Debian)
Content-Type: text/html
```

**Findings:**
- Successfully established a connection to port 80.
- Identified the HTTP service.
- Retrieved the Apache server banner.
- Identified the reported Apache version as 2.4.61.
- Observed Debian operating system information in the banner.

**Security Implication:**

Server banners may disclose software and version information that can help attackers identify technologies and research potential vulnerabilities.

**Recommendation:**

Minimize unnecessary server information disclosure and regularly update web server software.

### Task 6 – Netcat

**Objective:** Establish a TCP connection and retrieve FTP service banner information.

**Command used:**

```bash
nc 10.48.141.155 21
```

**Observed response:**

```text
220 ip-10-48-141-155.ap-south-1.compute.internal
FTP server (Version 6.4/OpenBSD/Linux-ftpd-0.17) ready.
```

**Findings:**
- Successfully connected to the FTP service on port 21.
- Retrieved the FTP server greeting.
- Identified the reported server implementation and version information.

**Security Implication:**

FTP does not provide encryption by default. Exposed FTP services and detailed service banners can provide useful information during reconnaissance.

**Recommendation:**

Use secure alternatives such as SFTP or FTPS, restrict access to authorized users and avoid unnecessary service information disclosure.

### Task 7 – Putting It All Together

Applied the networking concepts and techniques learned throughout the room.

The practical covered:

- Host connectivity testing.
- ICMP communication.
- Network path discovery.
- TCP-based service interaction.
- HTTP banner grabbing.
- FTP banner grabbing.

**Result:**

Successfully completed the practical exercises and applied the fundamental active reconnaissance techniques covered in the room.

## 5. Summary of Techniques Practiced

| Technique | Tool | Purpose |
|---|---|---|
| Host Discovery | Ping | Check target availability |
| ICMP Probing | Ping | Examine ICMP responses |
| Network Path Discovery | Traceroute | Identify network hops |
| TCP Traceroute | Traceroute | Explore TCP-based routing probes |
| TCP Connection | Telnet | Interact with remote services |
| HTTP Banner Grabbing | Telnet | Identify web server information |
| FTP Banner Grabbing | Netcat | Identify FTP service information |

## 6. Security Observations

The practical demonstrated several important reconnaissance concepts:

1. Active probing can help identify reachable hosts.
2. Network path discovery provides information about routing infrastructure.
3. Open services can be identified through direct TCP connections.
4. Service banners may reveal software implementation and version information.
5. Exposed services should be reviewed and securely configured.

## 7. Key Learning Outcomes

- Understood the fundamentals of active reconnaissance.
- Practiced ICMP-based connectivity testing.
- Learned how to interpret Ping statistics.
- Understood TTL and network hop discovery.
- Practiced Traceroute and TCP-based Traceroute.
- Established TCP connections using Telnet.
- Used Netcat for service interaction.
- Performed HTTP and FTP banner grabbing.
- Identified the importance of service information disclosure.

## 8. Conclusion

This practical provided hands-on experience with fundamental active reconnaissance techniques.

Using Ping, Traceroute, Telnet and Netcat, I explored host connectivity, network paths, TCP communication and service banner identification.

These techniques are essential during the reconnaissance phase of a Vulnerability Assessment and Penetration Testing (VAPT) engagement because they help identify reachable systems, exposed services and potentially useful infrastructure information.

## 9. Evidence

Screenshots documenting the practical exercises are maintained in the `Screenshots` directory.

Evidence categories:

- Ping connectivity results.
- Traceroute exercises.
- HTTP service banner.
- Apache server information.
- FTP service banner.
- Netcat connection results.

## 10. References

- [TryHackMe](https://tryhackme.com/)
- [Ping Manual](https://man7.org/linux/man-pages/man8/ping.8.html)
- [Traceroute Manual](https://man7.org/linux/man-pages/man8/traceroute.8.html)
- [Netcat Documentation](https://nc110.sourceforge.io/)
- [Telnet Documentation](https://man7.org/linux/man-pages/man1/telnet.1.html)

---

**Platform:** TryHackMe

**Room:** Active Reconnaissance

**Assessment Phase:** Active Reconnaissance

**Status:** Completed

**Disclaimer:** All practical activities were conducted within the authorized TryHackMe training environment.

## Practical Evidence

### 1. Ping Results
![Ping Results](Screenshots/01-Ping-Results.png)

### 2. Telnet Connection
![Telnet Connection](Screenshots/02-Telnet-Connection.png)

### 3. HTTP Server Banner
![HTTP Server Banner](Screenshots/03-HTTP-Server-Banner.png)

### 4. Netcat Connection
![Netcat Connection](Screenshots/04-Netcat-Connection.png)

### 5. FTP Service Banner
![FTP Service Banner](Screenshots/05-FTP-Service-Banner.png)