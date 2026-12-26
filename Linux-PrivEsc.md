# Linux Enumeration

> Collect system information to identify potential **Privilege Escalation Vectors**.

---

## System Information

### Hostname

```bash
hostname
```

**Purpose**
- Display the target hostname (may reveal the server's role).

---

### Kernel & OS Information

```bash
uname -a
cat /proc/version
cat /etc/issue
```

**Purpose**
- Identify the Linux distribution and kernel version.
- Search for potential Kernel Exploits.

---

## User Enumeration

### Current User & Groups

```bash
id
```

**Purpose**
- Display the current user and group memberships.
- Look for privileged groups (e.g., `sudo`, `docker`, `lxd`, `adm`, `disk`).

---

### Sudo Privileges

```bash
sudo -l
```

**Purpose**
- List commands that can be executed with `sudo`.

---

### Environment Variables

```bash
env
```

**Focus On**
- `PATH` → Check for possible **PATH Hijacking** opportunities.

---

## Process Enumeration

### Running Processes

```bash
ps aux
```

**Purpose**
- Identify services running as **root**.
- Look for unusual processes or exposed credentials.

---

### Command History

```bash
history
```

**Purpose**
- Search for passwords, tokens, SSH commands, or sensitive administrative commands.

---

## Automated Enumeration (LinPEAS)

### Run LinPEAS

```bash
chmod +x linpeas.sh
./linpeas.sh
```

### Filter Important Results

```bash
./linpeas.sh | grep -Ei "sudo|SUID|Capabilities|Cron|Writable|Password|SSH|Docker|LXD|Kernel|NFS"
```

**Focus On**
- Sudo privileges
- SUID binaries
- Linux Capabilities
- Cron Jobs
- Writable files/directories
- Passwords & Credentials
- SSH Keys
- Docker / LXD
- Kernel Version
- NFS Shares

---

## Useful `find` Commands

### SUID Files

```bash
find / -perm -u=s -type f 2>/dev/null
```

Search for SUID binaries.

---

### Writable Directories

```bash
find / -writable -type d 2>/dev/null
```

Search for writable directories.

---

### Writable Files

```bash
find / -writable -type f 2>/dev/null
```

Search for writable files.

---

### Linux Capabilities

```bash
getcap -r / 2>/dev/null
```

List files with Linux Capabilities.

---

### Interesting Files

```bash
find / -name "*.conf" 2>/dev/null
find / -name "*.bak" 2>/dev/null
find / -name "*.log" 2>/dev/null
```

Search for configuration, backup, and log files that may contain useful information.
