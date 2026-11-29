# 🛡️ Network Security Hardening & Vulnerability Assessment Lab

📄 **[View Full Presentation Deck (PDF)](./K.Cuffy%20Final%20Project%20SEC285.pdf)**  
**Environment:** Kali Linux, Ubuntu Server, Metasploitable2 (`192.168.105.0/24`)  
**Tools:** Nmap, Netcat, Wireshark, Nessus Essentials, GnuPG, `iptables`, Google Authenticator (PAM)

---

## 📋 Executive Summary
Conducted an end-to-end offensive reconnaissance, vulnerability assessment, and defensive hardening lab across a simulated enterprise virtual network (`192.168.105.0/24`). Identified critical unencrypted protocols and service vulnerabilities, then implemented host-based firewall rules, asymmetric PGP encryption, and Time-Based One-Time Password (TOTP) Multi-Factor Authentication to secure system access.

---

## 🔍 Phase 1: Reconnaissance & Vulnerability Assessment

### 1. Network Discovery & Service Enumeration (`Nmap` & `Netcat`)
![Netcat Banner Grabbing](images/netcat-banners.png)

* Executed host discovery and TCP port scans across `192.168.105.0/24` using `nmap -Pn` to map exposed attack surfaces on target host `192.168.105.55`.
* Identified **23 open services**, including high-risk legacy protocols: **Telnet (23/tcp)**, **FTP (21/tcp)**, **SMB (445/tcp)**, **RMI Registry (1099/tcp)**, and **VNC (5900/tcp)**.
* Performed manual banner grabbing via **Netcat** (`nc -n -w5`) to confirm service versions, identifying vulnerable builds including `vsFTPd 2.3.4` and `OpenSSH 4.7p1`.

### 2. Cleartext Credential Interception (`Wireshark`)
![Wireshark Telnet TCP Stream](images/wireshark-telnet.png)

* Captured live network traffic on `eth0` during an active Telnet session (`tcp.stream eq 0`).
* Reconstructed the TCP stream in **Wireshark** to demonstrate the risk of unencrypted management protocols, successfully capturing plaintext login prompts and authentication traffic (`msfadmin`).

### 3. Automated Vulnerability Scanning (`Nessus Essentials`)
![Nessus Essentials Vulnerability Summary](images/nessus-report.png)

* Conducted a vulnerability scan against `192.168.105.55` using **Nessus Essentials**.
* **Scan Findings:** Identified **6 Critical**, **3 High**, **15 Medium**, and **3 Low** severity vulnerabilities (112 informational findings), establishing a prioritized remediation baseline.

---

## 🛡️ Phase 2: Defensive Hardening & Access Controls

### 1. Host-Based Firewall Enforcement (`iptables`)
![iptables INPUT DROP & Nmap Verification](images/iptables-nmap.png)

* Implemented a default-deny inbound traffic policy on the Linux host using:
  ```bash
  sudo iptables --policy INPUT DROP


Verified defense efficacy via follow-up Nmap scans, confirming that previously exposed ports transitioned from open to filtered (1,000 scanned ports filtered).

2. Cryptographic Data Protection (GnuPG)
![GnuPG Key Generation & File Decryption](images/gpg-encryption.png)

Generated a 3072-bit RSA key pair (rsa3072) with subkeys and revocation certificates for secure file handling.Encrypted sensitive plaintext files using GPG (AES256) and validated data integrity through controlled decryption workflows.

3. Multi-Factor Authentication (Google Authenticator / PAM)
![Ubuntu Google Authenticator MFA Login](images/ubuntu-mfa.png)

Hardened Ubuntu Server authentication by integrating Google Authenticator TOTP into the system login flow, requiring a dynamic 6-digit verification code alongside standard credentials.

5. Governance & Policy Alignment (BYOD)

Drafted a corporate Bring Your Own Device (BYOD) security policy governing endpoint patching, vulnerability management, and access controls for personal devices connecting to enterprise resources.


🎯 MITRE ATT&CK® & Defensive MappingLab ActivityMITRE ATT&CK Technique / MitigationNmap & Netcat EnumerationT1046 – Network Service DiscoveryWireshark Telnet SniffingT1040 – Network Sniffing / T1552 – Unsecured CredentialsFirewall Policy (iptables)M1030 – Network Segmentation / M1031 – Network Intrusion PreventionUbuntu TOTP IntegrationM1032 – Multi-factor AuthenticationGPG File EncryptionM1041 – Encrypt Sensitive Information
