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

## Active Recon

Active reconnaissance collects information **by directly interacting with the target**. It may be detected because it sends requests to the target's infrastructure.

### Active Enumeration
```bash
amass enum -active -d example.com,test.com,target.org
```

---

### Full Active Scan
```bash
amass intel -active -asn 15169 -ip
```

> Uses active techniques (such as certificate grabbing and other active methods) to discover more assets and display their IP addresses.
