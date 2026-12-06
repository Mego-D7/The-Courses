# Recon

## 1- WHOIS

### Example
```bash
whois example.com
```

### Useful Information
- Domain Name
- Registrar
- Registrant Organization (if available)
- Creation Date
- Expiration Date
- Updated Date
- Name Servers
- Domain Status
- ASN (for IP WHOIS)
- CIDR (for IP WHOIS)
- NetRange / IP Range
- Organization Name
- Country

---

## 2- Amass

### Passive Recon

Passive reconnaissance collects information **without directly interacting with the target**. It uses public sources such as WHOIS, DNS records, Certificate Transparency logs, and search engines.

#### Passive Enumeration
```bash
amass enum -passive -d example.com,test.com,target.org
```

---

### 1. Reverse WHOIS
```bash
amass intel -whois -d example.com
```

> Uses Reverse WHOIS to find other domains that may belong to the same company or owner. It helps you discover more root domains related to your target.

---

### 2. Search by Organization
```bash
amass intel -org "Google"
```

> Searches for the organization's name and finds the ASN numbers that belong to that company. These ASNs can be used to discover more network assets.

---

### 3. Search by ASN
```bash
amass intel -asn 15169
```

> Searches an ASN and finds domains, IP addresses, or other assets that are connected to this network.

---

### 4. Search by CIDR
```bash
amass intel -cidr 104.154.0.0/15
```

> Searches an IP range (CIDR) to find domains or hosts that belong to that network.

---

### Active Recon

Active reconnaissance collects information **by directly interacting with the target**. It may be detected because it sends requests to the target's infrastructure.

#### Active Enumeration
```bash
amass enum -active -d example.com,test.com,target.org
```

---

### Full Active Scan
```bash
amass intel -active -asn 15169 -ip
```

> Uses active techniques (such as certificate grabbing and other active methods) to discover more assets and display their IP addresses.

---

## 3- DNS Enumeration

### What is DNS Enumeration?

Collect DNS information to discover the target's infrastructure, subdomains, mail servers, name servers, IP addresses, and possible DNS misconfigurations.

---

### Useful Data

| Data | Why is it useful? |
|------|-------------------|
| A | Get IPv4 address → Port Scanning |
| AAAA | Discover IPv6 hosts |
| MX | Find mail servers → Email assessment |
| NS | Find DNS servers → Zone Transfer testing |
| TXT | Discover SPF, DKIM, DMARC, Cloud providers |
| CNAME | Detect third-party services & Subdomain Takeover |
| SOA | Basic DNS zone information |
| SRV | Discover internal services (LDAP, SIP, Kerberos...) |
| PTR | Reverse DNS → Discover hostnames |
| AXFR | If successful, reveals the entire DNS zone |
| Subdomains | Increase attack surface |

---

## DNSRecon

| Command | Purpose | Data Collected | Next Step |
|---------|---------|---------------|-----------|
| `dnsrecon -d example.com -t std` | Standard Enumeration | A, AAAA, MX, NS, SOA, TXT | Identify infrastructure |
| `dnsrecon -d example.com -t axfr` | Zone Transfer | Entire DNS Zone | Find hidden hosts |
| `dnsrecon -d example.com -D subdomains.txt -t brt` | Bruteforce Subdomains | Hidden Subdomains | HTTP Enumeration |
| `dnsrecon -r 104.18.0.0/24` | Reverse Lookup | PTR Records | Discover additional hosts |
| `dnsrecon -d example.com -t snoop` | Cache Snooping | Cached Records | Find recently used hosts |

---

## DNSenum

| Command | Purpose | Data Collected | Next Step |
|---------|---------|---------------|-----------|
| `dnsenum example.com` | Standard Enumeration | DNS Records + Subdomains | Recon |
| `dnsenum example.com --enum` | Full Enumeration | DNS Records, AXFR, Whois, Reverse DNS | Continue Recon |
| `dnsenum example.com -f subdomains.txt` | Bruteforce | Hidden Subdomains | HTTP Enumeration |

---

### Quick Notes

- **DNSRecon** → More professional and flexible.
- **DNSenum** → Faster all-in-one enumeration.
- **AXFR Success** → One of the best DNS misconfigurations.
- **Hidden Subdomains** → Scan with Nmap, httpx, ffuf, gobuster, etc.
- **TXT Records** → Reveal cloud providers and email configuration.
- **NS Records** → Test for Zone Transfer.
- **MX Records** → Assess email security.
- **PTR Records** → Discover additional assets.

---

## Quick Workflow

```text
WHOIS
   ↓
Amass
   ↓
DNS Enumeration
   ↓
Nmap
   ↓
HTTP Enumeration
```
