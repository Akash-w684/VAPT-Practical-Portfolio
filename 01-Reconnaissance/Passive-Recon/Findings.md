# Reconnaissance Findings

## Assessment Summary

| Item | Details |
|---|---|
| Assessment Type | Passive Reconnaissance |
| Target | TryHackMe training domains and public search queries |
| Tools | WHOIS, nslookup, DNSDumpster, Shodan |

## Finding 1 – Domain Registration Information

**Technique:** WHOIS Lookup

**Observation:** Domain registration information was publicly accessible, including registrar, registration date and nameservers.

**Security Implication:** Registration metadata can help an attacker understand domain infrastructure and identify relevant service providers.

**Recommendation:** Use domain privacy protection where appropriate and maintain accurate registration security controls.

## Finding 2 – DNS TXT Records

**Technique:** DNS TXT Enumeration

**Observation:** A TXT record was successfully retrieved from the exercise domain.

**Security Implication:** Improperly configured TXT records may expose unnecessary organizational or verification information.

**Recommendation:** Review DNS TXT records regularly and remove outdated or unnecessary entries.

## Finding 3 – Subdomain and Infrastructure Discovery

**Tool:** DNSDumpster

**Observation:** The tool displayed subdomains, IP mappings, hosting information and DNS relationships.

**Security Implication:** Publicly discoverable subdomains can reveal an organization's external attack surface.

**Recommendation:** Maintain an inventory of subdomains and remove unused or abandoned entries.

## Finding 4 – Public Service Information

**Tool:** Shodan

**Observation:** Search results provided information about publicly indexed Apache and Nginx services, including banners and ports.

**Security Implication:** Service banners and exposed metadata may help attackers identify technologies and prioritize further research.

**Recommendation:** Minimize unnecessary banner disclosure and regularly review internet-facing services.

## Conclusion

The exercise demonstrated how passive reconnaissance can collect useful information from publicly available sources without directly exploiting the target.

**Assessment Result:** Passive information-gathering techniques successfully demonstrated.