# Recon README

A practical reconnaissance cheat sheet for quick review and field use.

## Table of Contents
1. [WHOIS](#1-whois)
2. [Amass](#2-amass)
3. [DNS Enumeration](#3-dns-enumeration)
4. [theHarvester](#4-theharvester)
5. [Shodan](#5-shodan)
6. [Censys.io](#6-censysio)
7. [Web Archive / Wayback](#7-web-archive--wayback)
8. [GitHub Recon](#8-github-recon)
9. [Pastebin (Data Leaked)](#9-pastebin-data-leaked)
10. [Have I Been Pwned](#10-have-i-been-pwned)
11. [FOCA](#11-foca)
12. [Stack Overflow](#12-stack-overflow)
13. [enum4linux](#13-enum4linux)
14. [Hackvister / Hackviser](#14-hackvister--hackviser)
15. [Quick Workflow](#quick-workflow)

---

## 1- WHOIS

### Example
```bash
whois example.com
```
```bash
whois -h whois.cymru.com " -v <IP>"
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

### Why it matters
WHOIS helps identify the owner, registration details, and infrastructure hints related to a domain or IP range.

---

## 2- Amass

### Passive Recon
Passive reconnaissance collects information **without directly interacting with the target**. It uses public sources such as WHOIS, DNS records, Certificate Transparency logs, and search engines.

#### Passive Enumeration
```bash
amass enum -passive -d example.com,test.com,target.org
```

### Intel Commands

#### 1. Reverse WHOIS
```bash
amass intel -whois -d example.com
```

Uses Reverse WHOIS to find other domains that may belong to the same company or owner. It helps you discover more root domains related to your target.

#### 2. Search by Organization
```bash
amass intel -org "Google"
```

Searches for the organization's name and finds the ASN numbers that belong to that company. These ASNs can be used to discover more network assets.

#### 3. Search by ASN
```bash
amass intel -asn 15169
```

Searches an ASN and finds domains, IP addresses, or other assets that are connected to this network.

#### 4. Search by CIDR
```bash
amass intel -cidr 104.154.0.0/15
```

Searches an IP range (CIDR) to find domains or hosts that belong to that network.

### Active Recon
Active reconnaissance collects information **by directly interacting with the target**. It may be detected because it sends requests to the target's infrastructure.

#### Active Enumeration
```bash
amass enum -active -d example.com,test.com,target.org
```

#### Full Active Scan
```bash
amass intel -active -asn 15169 -ip
```

Uses active techniques (such as certificate grabbing and other active methods) to discover more assets and display their IP addresses.

---

## 3- DNS Enumeration

### What is DNS Enumeration?
Collect DNS information to discover the target's infrastructure, subdomains, mail servers, name servers, IP addresses, and possible DNS misconfigurations.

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

### DNSRecon

| Command | Purpose | Data Collected | Next Step |
|---------|---------|---------------|-----------|
| `dnsrecon -d example.com -t std` | Standard Enumeration | A, AAAA, MX, NS, SOA, TXT | Identify infrastructure |
| `dnsrecon -d example.com -t axfr` | Zone Transfer | Entire DNS Zone | Find hidden hosts |
| `dnsrecon -d example.com -D subdomains.txt -t brt` | Bruteforce Subdomains | Hidden Subdomains | HTTP Enumeration |
| `dnsrecon -r 104.18.0.0/24` | Reverse Lookup | PTR Records | Discover additional hosts |
| `dnsrecon -d example.com -t snoop` | Cache Snooping | Cached Records | Find recently used hosts |

### DNSenum

| Command | Purpose | Data Collected | Next Step |
|---------|---------|---------------|-----------|
| `dnsenum example.com` | Standard Enumeration | DNS Records + Subdomains | Recon |
| `dnsenum example.com --enum` | Full Enumeration | DNS Records, AXFR, Whois, Reverse DNS | Continue Recon |
| `dnsenum example.com -f subdomains.txt` | Bruteforce | Hidden Subdomains | HTTP Enumeration |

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

## 4- theHarvester

### What is it?
A passive recon tool for collecting emails, subdomains, hosts, people names, and DNS-related data from public sources.

### Useful Data
- Emails
- Subdomains
- Hosts
- Employee names
- DNS records
- Public sources

### Commands
```bash
theHarvester -d example.com -b all
theHarvester -d example.com -b google
theHarvester -d example.com -b bing
```

### Use It For
- Quick target profiling
- Finding subdomains and emails
- Feeding results into Amass, DNS tools, and GitHub searches

---

## 5- Shodan

### What is it?
Search engine for internet-exposed devices and services. It is useful for finding open ports, service banners, hostnames, screenshots, and for filtering results by domain, ASN, product, or page title.

### Useful Data
- Open ports
- Service banners
- Hostnames
- Product fingerprints
- Screenshots
- ASN / domain context

### Commands
```bash
shodan init <KEY>
shodan info
shodan myip
shodan count "q"
shodan search "q"
shodan host <IP>
shodan domain <domain>
```

### Filters
```text
port:
org:
country:
http.title:
net:
product:
```

### Use It For
- Confirm what is exposed publicly
- Pivot from one host to related assets
- Build an exposed-host map

---

## 6- Censys.io

### What is it?
Search engine for hosts, certificates, DNS names, and exposed services. It helps pivot from one asset to related ones.

### Useful Data
- Hosts
- Services and ports
- DNS names
- Certificates
- Web properties

### Commands
```bash
censys config
censys search "services.port:443"
censys search "cert.names=censys.com" -n 5
censys view host <IP>
censys aggregate "services.port:80"
```

### Filters
```text
autonomous_system.asn:
services.service_name:
names:
```

### Use It For
- Map public infrastructure
- Pivot from certificate to host
- Find services related to a domain or ASN

---

## 7- Web Archive / Wayback

### What is it?
Archived snapshots of websites and old URLs.

### Commands
```bash
https://archive.org/wayback/available?url=example.com
curl "https://web.archive.org/cdx/search/cdx?url=example.com&output=json&limit=10&fl=timestamp,original,statuscode"
waybackurls example.com
gau example.com
waybackpy --url https://example.com --oldest
curl -X POST https://web.archive.org/save/https://example.com
```

### Use It For
- Recover deleted pages
- Find old endpoints and JS files
- Compare past and current structure

---

## 8- GitHub Recon

### What is it?
Public GitHub search and repository analysis to find code, secrets, configs, and internal references.

### Manual Search Examples
```text
"example.com" password
org:target-org filename:.env
org:target-org "aws_secret"
```

### Tools
```bash
gitleaks git -v .
gitleaks dir -v ./project
gitleaks git --log-opts="--since=2024-01-01" .
gitrob -github-access-token TOKEN org
```

### Useful Data
- Source code
- Config files
- API keys
- Tokens
- Domain references
- Internal paths
- Commit history

### Use It For
- Secret hunting
- Repo exposure review
- Finding exposed internal paths and naming patterns

---

## 9- Pastebin (Data Leaked)

### What is it?
A public paste service where leaked notes, configs, snippets, and credentials may appear.

### Useful Data
- Leaked credentials
- API keys
- Internal notes
- Config fragments
- Usernames / emails

### Commands / Dorks
```bash
site:pastebin.com "example.com"
site:pastebin.com "api_key" OR "secret"
site:pastebin.com "example.com" -tutorial
curl "https://psbdmp.ws/api/search/v3/target@example.com" | jq .
```

### Use It For
- Leak hunting
- Finding reused usernames
- Discovering exposed internal strings

---

## 10- Have I Been Pwned

### What is it?
A breach-exposure checker for emails and verified domains.

### Useful Data
- Breached email addresses
- Breach names
- Exposure scope

### Commands / Use
```bash
curl -H "hibp-api-key: KEY" -H "User-Agent: App" https://haveibeenpwned.com/api/v3/breachedaccount/test@example.com
curl https://api.pwnedpasswords.com/range/5BAA6
site:haveibeenpwned.com "breaches"
```

### Use It For
- Domain breach checks
- Password reuse risk review
- Incident response planning

---

## 11- FOCA

### What is it?
A metadata extraction and document analysis tool for Windows.

### Practical Use
- Create a project for the domain
- Search public documents
- Download files
- Extract metadata
- Resolve names to IPs

### Useful Data
- Metadata
- Usernames
- Software versions
- File paths
- Hidden URLs and internal clues

---

## 12- Stack Overflow

### What is it?
Public Q&A site that can reveal technology stack, error messages, and code patterns.

### Search Examples
```text
[python] parse json response
[sql-injection] answers:1 hasaccepted:yes
is:answered docker network bridge
site:stackoverflow.com "ConnectionResetError"
site:stackoverflow.com "API_KEY" OR "secret"
```

### Use It For
- Search exact error messages
- Search product names and stack traces
- Find public clues about internal tools or services

---

## 13- enum4linux

### What is enum4linux?
enum4linux is an SMB enumeration tool used to gather information from Windows systems over SMB (ports 139/445). It combines several SMB/RPC enumeration techniques into a single tool.

### Most Useful Commands

| Command | Purpose | Data Collected | Next Step |
|---------|---------|---------------|-----------|
| `enum4linux -a <IP>` | Full Enumeration | Users, Groups, Shares, OS, Domain, Password Policy | Start Here |
| `enum4linux -U <IP>` | Enumerate Users | Local/Domain Users | Password Attack |
| `enum4linux -G <IP>` | Enumerate Groups | Windows Groups | Privilege Analysis |
| `enum4linux -S <IP>` | Enumerate Shares | SMB Shares | smbclient |
| `enum4linux -P <IP>` | Password Policy | Lockout, Min Length | Password Spraying |
| `enum4linux -D <IP>` | Domain Info | Domain Name & SID | AD Enumeration |
| `enum4linux -o <IP>` | OS Information | Windows Version | Choose Exploits |
| `enum4linux -u USER -p PASS <IP>` | Authenticated Enumeration | More Detailed Results | Full Enumeration |

### Common Options

| Option | Description |
|--------|-------------|
| `-a` | Run all major enumeration modules |
| `-U` | Enumerate users |
| `-G` | Enumerate groups |
| `-S` | Enumerate shares |
| `-P` | Display password policy |
| `-D` | Display domain information |
| `-o` | Display operating system information |
| `-u` | Specify username |
| `-p` | Specify password |

### Typical Workflow
```bash
# Anonymous Enumeration
enum4linux -a 192.168.1.10

# If credentials are found
enum4linux -u john -p Password123 -a 192.168.1.10
```

---

## 14- Hackvister / Hackviser

### What is it?
A training / practice platform rather than a live recon tool.

### Practical Use
- Use it for practice labs
- Train recon workflow safely
- Search the site by keyword or tag if that is the platform you mean

### Use It For
- Safe recon practice
- Repeating the same workflow on labs
- Building skill before touching real targets

---

## Quick Workflow

```text
WHOIS
   ↓
Amass
   ↓
DNS Enumeration
   ↓
theHarvester
   ↓
Shodan / Censys
   ↓
Wayback
   ↓
GitHub Recon
   ↓
Pastebin / HIBP
   ↓
FOCA
   ↓
Stack Overflow
   ↓
Nmap
   ↓
HTTP Enumeration
```
