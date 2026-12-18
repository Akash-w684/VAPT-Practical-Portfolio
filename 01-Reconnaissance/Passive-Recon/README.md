# TryHackMe – Passive Reconnaissance

## 1. Lab Overview

- **Platform:** TryHackMe
- **Room:** Passive Reconnaissance
- **Category:** Reconnaissance
- **Difficulty:** Beginner
- **Focus:** Passive Information Gathering

## 2. Objectives

- Understand passive reconnaissance techniques.
- Perform WHOIS lookups.
- Enumerate DNS TXT records.
- Identify subdomains and DNS infrastructure.
- Explore publicly available information using Shodan.

## 3. Tools Used

| Tool | Purpose |
|---|---|
| WHOIS | Domain registration information |
| nslookup | DNS record enumeration |
| DNSDumpster | DNS and subdomain reconnaissance |
| Shodan | Internet-facing service research |

## 4. Methodology

### 4.1 WHOIS Lookup

Command:

`whois tryhackme.com`

The lookup was used to identify domain registration information, registrar details, creation date and nameservers.

**Observations:**
- Domain creation date: 5 July 2018
- Registrar: NameCheap, Inc.
- Nameservers: Cloudflare

### 4.2 DNS TXT Record Enumeration

Command:

`nslookup -type=TXT thmlabs.com`

The command retrieved the TXT record published for the exercise domain.

TXT records can contain domain verification data, email security policies and other publicly accessible information.

### 4.3 DNSDumpster

Target:

`tryhackme.com`

DNSDumpster was used to examine:
- Discovered subdomains
- Associated IP addresses
- Hosting providers
- DNS infrastructure
- Service and banner information

### 4.4 Shodan

Search queries:
- `tryhackme.com`
- `apache`
- `nginx`

The searches demonstrated how Shodan indexes publicly accessible internet-facing services and their metadata.

Observed examples included:
- Apache search results
- Nginx search results
- Service banners
- Commonly exposed ports

Note: Global Apache and Nginx search results are general research findings, not confirmed assets belonging to TryHackMe.

## 5. Key Learnings

- Understanding domain registration information.
- Identifying DNS records and nameservers.
- Discovering subdomains using passive reconnaissance.
- Understanding publicly indexed service information.
- Recognizing the importance of reducing unnecessary information exposure.

## 6. Evidence

Screenshots are available in the `Screenshots/` directory.

## 7. Security Recommendations

- Review publicly exposed DNS information.
- Remove unnecessary DNS records.
- Avoid exposing sensitive information in DNS TXT records.
- Regularly review internet-facing assets.
- Ensure exposed services are securely configured.

## 8. Disclaimer

This documentation is for educational purposes. All practical activities were performed within the authorized TryHackMe learning environment and through permitted public information sources.

## 9. References

- [TryHackMe](https://tryhackme.com/)
- [ICANN Lookup](https://lookup.icann.org/)
- [DNSDumpster](https://dnsdumpster.com/)
- [Shodan](https://www.shodan.io/)
- [Nmap Documentation](https://nmap.org/book/man.html)

## Practical Evidence

### 1. WHOIS Lookup
![WHOIS Lookup](Screenshots/1.WHOIS-Lookup.png)

### 2. DNS TXT Record
![DNS TXT Record](Screenshots/2.DNS-TXT-Record.png)

### 3. DNSDumpster Overview
![DNSDumpster Overview](Screenshots/3.DNSdumpster-Overview.png)

### 4. DNSDumpster Subdomains
![DNSDumpster Subdomains](Screenshots/4.DNSdumpster-Subdomains.png)

### 5. DNSDumpster DNS Map
![DNSDumpster DNS Map](Screenshots/5.DNSdumpster-DNS-map.png)

### 6. Shodan Apache Search
![Shodan Apache Search](Screenshots/6.Shodan-Apache-Search.png)

### 7. Shodan Nginx Search
![Shodan Nginx Search](Screenshots/7.Shodan-Nginx-Search.png)