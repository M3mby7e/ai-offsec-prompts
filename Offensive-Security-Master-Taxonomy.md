# Offensive Security Master Taxonomy & AI-Agent Prompt Library

**Purpose:** A single, exhaustive reference of every offensive-security domain, its sub-vulnerability classes, and the techniques/methodologies used to find and exploit them. Built to be fed into any autonomous / AI-driven penetration-testing framework — pentAGI, CAI, Strix, Nebula, HexStrike-AI, or any LLM agent with tool access — as scoped, category-by-category prompts.

**Author context:** Compiled for an offensive security engineer / bug-bounty program. Use only against systems you are explicitly authorized to test.

**How this library is organized**
- This file = the **master index**: every category, its sub-types, and techniques.
- `prompts/` = one file per category, each containing an **exhaustive long prompt** + a **concise short prompt** ready to paste into any AI pentest agent.

**Source frameworks distilled here:** Bugcrowd VRT, OWASP (WSTG, API Top 10 2023, Mobile Top 10 2024 / MASVS / MASTG, LLM Top 10 2025, IoT Top 10, ASVS, Firmware Analysis), PortSwigger Web Security Academy, PTES, MITRE ATT&CK (Enterprise, Cloud, Mobile, ICS), NIST SP 800-115, HackTricks / HackTricks Cloud, HackerOne weakness taxonomy (CWE), HTB / HTB Academy, OffSec (PEN-200/210/300), PayloadsAllTheThings, SWC Registry / DASP Top 10, ATT&CK for ICS, ENISA signalling-security, SANS course scopes, and practitioner write-ups (Medium / LinkedIn / conference talks).

---

## 0. Universal Engagement Methodology (applies to every category)

Every prompt below assumes this 7-phase backbone (PTES + ATT&CK aligned):

1. **Scoping & Rules of Engagement** — authorization, scope boundaries, blackout windows, data-handling, escalation contacts, safety constraints (especially OT/ICS, medical, automotive).
2. **Reconnaissance (Passive → Active)** — OSINT, asset discovery, attack-surface mapping.
3. **Enumeration & Fingerprinting** — services, versions, technologies, users, configs.
4. **Vulnerability Identification** — automated scanning + manual analysis + logic review.
5. **Exploitation** — proof-of-concept, controlled, least-damage-first.
6. **Post-Exploitation** — privilege escalation, lateral movement, persistence, data-access proof, pivoting.
7. **Reporting** — finding, CVSS/VRT severity, evidence, reproduction, business impact, remediation.

**Cross-cutting techniques used in nearly every category:** OSINT, subdomain/asset discovery, port/service scanning, credential attacks (spraying, stuffing, brute, default creds), secrets discovery, misconfiguration review, known-CVE matching, chaining low-severity issues into high-impact, and abuse of trust relationships.

---

## 1. Web Application Security

**Reference:** OWASP WSTG v4.2 (12 categories), OWASP Top 10 2021, PortSwigger Web Security Academy, Bugcrowd VRT.

### 1.1 Reconnaissance & mapping
- Domain & subdomain enumeration (passive: crt.sh, CT logs, Amass, subfinder, Shodan, Censys; active: bruteforce, permutation, DNS zone transfer).
- Virtual host / vhost discovery, host-header based routing.
- Content discovery: directory/file brute-force, backup files, `.git`/`.svn`/`.DS_Store`, `robots.txt`, `sitemap.xml`, swagger/openapi, `.well-known`.
- Parameter discovery (Arjun, ParamSpider, x8), hidden parameters, wayback/gau/katana URL mining.
- Technology fingerprinting (Wappalyzer, WhatWeb), WAF detection (wafw00f), CDN/origin discovery.
- JavaScript analysis: endpoints, secrets, API keys, source maps, DOM sinks.

### 1.2 Injection
- **SQL injection** — error-based, union-based, boolean/blind, time-based, out-of-band (OAST), second-order, stacked queries; bypassing WAF/filters.
- **NoSQL injection** — MongoDB/operator injection, auth bypass, blind NoSQLi.
- **Command injection / OS command** — blind, time-based, out-of-band.
- **Server-Side Template Injection (SSTI)** — Jinja2, Twig, Freemarker, Velocity, ERB → RCE.
- **Client-Side Template Injection (CSTI)** — AngularJS sandbox escape.
- **LDAP / XPath / XQuery / SMTP / IMAP / CRLF / Header injection**.
- **ORM / HQL injection**, **GraphQL injection**, **SSI (server-side includes)**, **ESI injection**, **expression language injection**.
- **Code injection** (eval, deserialization-driven).

### 1.3 Cross-Site Scripting (XSS)
- Reflected, Stored, DOM-based, Blind, Self-XSS (+ chaining), Universal XSS (UXSS), Mutation XSS (mXSS).
- Context breakouts (HTML, attribute, JS, URL, CSS), filter/sanitizer bypass, CSP bypass, polyglots.

### 1.4 Access control & authorization
- IDOR / BOLA (horizontal & vertical), broken function-level authorization, forced browsing.
- Privilege escalation, mass assignment / autobinding, parameter-based access control.
- Path-based access control bypass, HTTP method bypass, referer-based control bypass.
- Multi-tenancy isolation failures.

### 1.5 Authentication & session
- Credential brute-force, password spraying, credential stuffing, default creds.
- Username enumeration, weak password policy, broken "remember me", verbose auth errors.
- MFA bypass / flaws, OTP brute-force / reuse / race, weak rate limiting.
- Password reset flaws (host-header poisoning, token leakage/predictability, account takeover).
- Session fixation, session prediction, insufficient session expiration, concurrent sessions, logout flaws.
- JWT attacks (alg=none, weak secret, key confusion, `jku`/`kid` injection, claim tampering).
- OAuth 2.0 / OIDC flaws (redirect_uri abuse, CSRF on callback, token leakage, `state` missing, implicit-flow theft, scope abuse).
- SAML flaws (signature wrapping/XSW, comment injection, unsigned assertions).

### 1.6 Server-side request & file issues
- **SSRF** — basic, blind, semi-blind; cloud metadata (169.254.169.254), internal port scan, protocol smuggling (gopher/dict/file), DNS rebinding, redirect-based SSRF filter bypass.
- **Path traversal / LFI / RFI** — log poisoning, wrapper abuse (php://, data://, zip://), null byte, RFI to RCE.
- **File upload** — webshell upload, content-type/extension/magic-byte bypass, polyglot files, path traversal in filename, image/SVG/XXE via upload, ImageTragick, zip-slip.
- **XXE** — in-band, blind/OOB, billion-laughs (DoS), XXE via file upload (SVG/DOCX), parameter entities.

### 1.7 Request/response & protocol-level
- **CSRF** — classic, JSON CSRF, token bypass, SameSite considerations.
- **HTTP request smuggling** — CL.TE, TE.CL, TE.TE, CL.CL, HTTP/2 downgrade, H2.CL/H2.TE.
- **Host header attacks** — cache poisoning, password-reset poisoning, routing-based SSRF, web cache deception.
- **Web cache poisoning / deception**, **CORS misconfiguration** (reflected origin, null origin, trusted-subdomain).
- **Clickjacking** (UI redress), **tabnabbing**, **CSWSH (cross-site websocket hijacking)**, **postMessage abuse**.
- **Open redirect**, **CRLF / HTTP response splitting**.

### 1.8 Logic, deserialization & modern classes
- **Business logic flaws** — workflow bypass, price/quantity manipulation, coupon/loyalty abuse, replay, parameter tampering, insufficient anti-automation.
- **Race conditions** — limit-overrun, TOCTOU, single-packet attack, multi-step race.
- **Insecure deserialization** — Java (ysoserial), .NET, PHP (POP chains), Python pickle, Ruby, Node.
- **Prototype pollution** — client-side & server-side, gadget chains.
- **GraphQL** — introspection, batching/DoS, injection, IDOR via node IDs, field suggestion abuse.
- **WebSockets** — auth, message tampering, CSWSH.
- **Web LLM attacks** — prompt injection via app features (see §13).

### 1.9 Information disclosure & misc
- Verbose errors/stack traces, debug endpoints, source code disclosure, exposed `.env`/config.
- Sensitive data in responses/JS, version disclosure, directory listing.
- Subdomain takeover (dangling DNS), dependency confusion, exposed admin panels, default installs.
- Secrets in client-side code, exposed API keys, hardcoded credentials.

---

## 2. API Security (REST / GraphQL / SOAP / gRPC / WebSocket)

**Reference:** OWASP API Security Top 10 2023, OWASP WSTG, PortSwigger API testing.

### 2.1 OWASP API Top 10 (2023)
1. **API1 Broken Object Level Authorization (BOLA/IDOR)** — object ID tampering, UUID guessing, nested-object access.
2. **API2 Broken Authentication** — weak tokens, JWT flaws, no rate-limit on auth, credential stuffing.
3. **API3 Broken Object Property Level Authorization** — excessive data exposure + mass assignment.
4. **API4 Unrestricted Resource Consumption** — no rate/size limits, billing abuse, batching, pagination abuse.
5. **API5 Broken Function Level Authorization** — admin function access, HTTP method abuse, hidden endpoints.
6. **API6 Unrestricted Access to Sensitive Business Flows** — automation abuse (scalping, spam, scraping).
7. **API7 SSRF** — URL parameters fetched server-side.
8. **API8 Security Misconfiguration** — CORS, verbose errors, missing hardening, unpatched.
9. **API9 Improper Inventory Management** — shadow/zombie APIs, old versions (v1/v2), staging endpoints.
10. **API10 Unsafe Consumption of APIs** — trusting third-party API data, redirect chains.

### 2.2 API-specific techniques
- Endpoint discovery (swagger/openapi, GraphQL introspection, mobile/JS extraction, fuzzing).
- Auth scheme analysis (API keys, OAuth, JWT, HMAC, mTLS), token leakage.
- Method/verb tampering, content-type confusion, parameter pollution.
- GraphQL: introspection, deep/nested query DoS, alias batching brute-force, injection, authorization bypass.
- gRPC/Protobuf reflection & fuzzing; SOAP/XML (XXE, WS-Security flaws, SOAPAction spoofing).
- Rate-limit & WAF bypass, replay, idempotency abuse.

---

## 3. Network & Infrastructure (External & Internal, IPs/Ports/Services)

**Reference:** PTES, NIST SP 800-115, OSCP/PEN-200, HackTricks pentesting-network.

### 3.1 Discovery & enumeration
- Host discovery (ICMP, ARP, TCP/UDP sweeps), IPv4/IPv6 ranges, ASN/CIDR mapping.
- Port scanning (TCP SYN/connect/ACK/FIN/Xmas/Null, UDP), full-range + service/version detection.
- Service fingerprinting, banner grabbing, OS detection, SNMP/SMB/NetBIOS/RPC enumeration.
- Mass scanning (masscan, RustScan) → targeted (nmap NSE).

### 3.2 Per-service attack surface
- **SMB/NetBIOS (139/445):** null sessions, share enumeration, EternalBlue/MS17-010, SMB signing, relay, RID cycling.
- **RPC/MSRPC (135):** endpoint mapper, DCOM, lateral movement.
- **LDAP (389/636):** anonymous bind, enumeration (see AD §5).
- **Kerberos (88):** roasting, pre-auth (see §5).
- **RDP (3389):** BlueKeep, NLA bypass, cred attacks, MITM.
- **SSH (22):** key/cred attacks, weak ciphers, agent hijacking, port forwarding abuse.
- **FTP (21):** anonymous, bounce, cleartext creds.
- **SMTP/IMAP/POP3:** open relay, user enum (VRFY/EXPN), creds.
- **SNMP (161):** default community strings, write access, info leak (v1/v2c), v3 attacks.
- **DNS (53):** zone transfer (AXFR), cache poisoning, subdomain enum, DNS tunneling.
- **NFS (2049):** exports, no_root_squash, mount abuse.
- **Databases (MSSQL 1433, MySQL 3306, PostgreSQL 5432, Oracle 1521, Redis 6379, Mongo 27017, Memcached 11211):** default/weak creds, unauthenticated access, command execution (xp_cmdshell, UDF), data exfiltration.
- **Web/admin (80/443/8080/8443):** see §1; management consoles, Jenkins, Tomcat manager, JMX, Elasticsearch/Kibana, RMI.
- **VPN/edge (IKE/IPsec 500, SSL-VPN):** aggressive-mode PSK, known device CVEs (Fortinet, Pulse, Citrix, Palo Alto).
- **Printers/IPMI/iLO/IoT mgmt:** default creds, PRET, IPMI cipher-zero / hash dump.

### 3.3 Network-layer attacks
- MITM: ARP spoofing, LLMNR/NBT-NS/mDNS poisoning (Responder), DHCP spoofing, IPv6 (mitm6/SLAAC).
- VLAN hopping, STP attacks, rogue DHCP/DNS, NAC bypass, 802.1X bypass.
- SSL/TLS issues: weak ciphers, expired/self-signed, Heartbleed, POODLE/BEAST/CRIME, STARTTLS stripping, cert validation.
- Pivoting & tunneling (SOCKS, port-forward, chisel, ligolo), firewall/IDS evasion.

---

## 4. Cloud Security (AWS / Azure / GCP / Kubernetes / Serverless)

**Reference:** HackTricks Cloud, MITRE ATT&CK Cloud, Pacu, ScoutSuite, Prowler, cloud CIS benchmarks.

### 4.1 Cross-cloud themes
- Identity & access management (IAM) misconfig & **privilege escalation paths**.
- Public storage exposure, secrets in code/metadata, over-permissive trust policies.
- Metadata service abuse (IMDSv1 SSRF → creds), credential theft & lateral movement.
- Logging/monitoring gaps (CloudTrail/Defender/Audit disabled), persistence.
- Cross-account / cross-tenant trust abuse, supply-chain via cloud build.

### 4.2 AWS
- **IAM privesc:** `iam:PassRole`+service, `sts:AssumeRole` misconfig, policy versioning, `iam:CreatePolicyVersion`, `lambda`/`glue`/`cloudformation`/`ec2` role abuse (Rhino/Pacu's ~20+ paths).
- **S3:** public buckets, ACL/policy misconfig, object ACLs, bucket takeover.
- **EC2/SSM:** instance metadata SSRF, SSM RunCommand, user-data secrets, EBS snapshot exposure.
- **Lambda:** env-var secrets, overprivileged exec role, event-injection.
- **Other:** Cognito misconfig, RDS snapshots public, ECR/ECS, Secrets Manager/SSM Param, SNS/SQS, CloudFront origin, Route53 takeover, KMS policy, Enumeration of account IDs.
- Tools: Pacu, ScoutSuite, Prowler, CloudMapper, enumerate-iam, awspx.

### 4.3 Azure / Entra ID
- Entra ID (Azure AD) enumeration, illicit consent grant, app registration/service-principal abuse.
- Managed identity abuse, IMDS, Azure RBAC privesc, Key Vault access, Storage account SAS/keys.
- Automation Runbooks, Function Apps, ARM template secrets, Conditional Access bypass, PRT theft.
- Hybrid: AAD Connect (PHS/PTA/seamless SSO) abuse, on-prem ↔ cloud pivots.
- Tools: AzureHound, ROADtools, MicroBurst, Stormspotter, AADInternals.

### 4.4 GCP
- IAM privesc (`iam.serviceAccountTokenCreator`, `actAs`, `setIamPolicy`, OS Login/metadata), service-account key abuse.
- GCS bucket exposure, Compute metadata, Cloud Functions/Run, BigQuery exfil, Org-policy gaps.
- Tools: ScoutSuite, GCP-IAM-Privilege-Escalation (Rhino), gcploit.

### 4.5 Kubernetes & containers (see also §14)
- Anonymous/over-permissive API server, exposed kubelet (10250), etcd exposure.
- RBAC privesc, service-account token abuse, pod escape, privileged pods, hostPath/hostPID/hostNetwork.
- Secrets in env/manifests, admission-controller bypass, sidecar abuse.
- Tools: kube-hunter, kube-bench, kubeaudit, Peirates, Stratus Red Team.

---

## 5. Active Directory & Windows

**Reference:** OffSec PEN-200/300, HackTricks AD, PayloadsAllTheThings AD, SpecterOps, ATT&CK Enterprise.

### 5.1 Enumeration
- Domain/forest mapping, users/groups/computers, GPOs, trusts, SPNs, ACLs (BloodHound/SharpHound/AzureHound).
- LDAP/RPC/SMB enumeration, null/guest sessions, password-policy, AS-REP-able & Kerberoastable accounts.
- LAPS/gMSA discovery, delegation settings, AdminSDHolder, certificate templates (Certify/Certipy).

### 5.2 Credential access & roasting
- **Kerberoasting** (TGS), **AS-REP roasting** (no preauth), offline cracking.
- LLMNR/NBT-NS/mDNS poisoning + **NTLM relay** (Responder + ntlmrelayx), SMB/LDAP/HTTP relay, **LDAP/LDAPS relay to ADCS**.
- Credential dumping: LSASS (Mimikatz/nanodump/comsvcs), SAM/SYSTEM, DPAPI, browser creds, **NTDS.dit** (DCSync/ntdsutil/vssadmin).
- Password spraying, default/weak creds, GPP cpassword (SYSVOL), credential files/shares.

### 5.3 Privilege escalation & lateral movement
- **Kerberos:** Pass-the-Ticket, Overpass-the-Hash, **Golden/Silver/Diamond/Sapphire tickets**, S4U abuse.
- **Delegation abuse:** unconstrained (printer bug/coerce), constrained, resource-based constrained delegation (RBCD).
- **NTLM:** Pass-the-Hash, relay; **coercion** (PetitPotam, PrinterBug/SpoolSample, DFSCoerce, ShadowCoerce).
- **ADCS (Certified Pre-Owned):** ESC1–ESC16 (template misconfig, NTLM relay to web enrollment, CA misconfig, certificate theft/persistence).
- ACL abuse (GenericAll/Write, WriteDACL, AddMember, ForceChangePassword), DCSync rights, GPO abuse, AdminSDHolder.
- Lateral movement: PsExec, WMI/WMIexec, WinRM, DCOM, SMBexec, scheduled tasks, services, RDP, SSH.
- Trust attacks: SID history abuse, cross-domain/forest TGT, foreign-group membership.

### 5.4 Local Windows privesc & persistence
- Misconfig: unquoted service paths, weak service/registry/file perms, AlwaysInstallElevated, autoruns, DLL hijacking/sideloading, PATH abuse.
- Token impersonation (Potato family: Juicy/Rotten/PrintSpoofer/GodPotato — `SeImpersonate`), `SeBackup`/`SeRestore`/`SeDebug`/`SeLoadDriver` abuse.
- UAC bypass, credential stores, scheduled tasks, registry run keys, WMI event subs, services, COM hijacking, BYOVD (vulnerable drivers).
- Kernel exploits / known CVEs, third-party software privesc.

### 5.5 Evasion (Windows)
- AMSI bypass, ETW patching, AppLocker/WDAC bypass, LOLBAS, PPL bypass, EDR unhooking, obfuscation, in-memory/reflective loading.

---

## 6. Linux / Unix Security

**Reference:** HackTricks Linux privesc, GTFOBins, OSCP.

- **Enumeration:** kernel/distro/version, SUID/SGID, capabilities, cron jobs, writable paths, sudo rights, env, mounts, services, network, containers.
- **Privilege escalation:** sudo misconfig (`sudo -l`, GTFOBins, `LD_PRELOAD`/`LD_LIBRARY_PATH`, sudoedit, CVEs like Baron Samedit), SUID abuse, capabilities (cap_setuid, cap_dac_*), writable cron/scripts, PATH hijack, wildcard injection (tar/rsync), NFS no_root_squash, Docker/LXC group, kernel exploits (DirtyCow, DirtyPipe, OverlayFS, PwnKit/polkit, nf_tables).
- **Credential/secret hunting:** SSH keys, history files, config secrets, `/etc/shadow`, keyrings, memory.
- **Persistence:** cron, systemd, SSH authorized_keys, LD_PRELOAD, rootkits, account creation, service backdoors.
- **Lateral movement:** SSH pivoting, key reuse, agent hijacking, tunneling.

---

## 7. Mobile Security (Android & iOS)

**Reference:** OWASP Mobile Top 10 2024, OWASP MASVS / MASTG, NowSecure.

### 7.1 OWASP Mobile Top 10 (2024)
M1 Improper Credential Usage · M2 Inadequate Supply Chain Security · M3 Insecure Authentication/Authorization · M4 Insufficient Input/Output Validation · M5 Insecure Communication · M6 Inadequate Privacy Controls · M7 Insufficient Binary Protections · M8 Security Misconfiguration · M9 Insecure Data Storage · M10 Insufficient Cryptography.

### 7.2 Techniques (both platforms)
- Static analysis: decompile (APKTool/jadx, Hopper/Ghidra), manifest/Info.plist review, secrets/hardcoded keys, exported components, allowBackup, debuggable, ATS/cleartext config.
- Dynamic analysis: Frida/Objection instrumentation, runtime hooking, method tracing.
- Insecure storage: SharedPreferences/SQLite/Keychain/Keystore, plist, logs, screenshots/cache, external storage.
- Insecure comms: TLS misconfig, **certificate pinning bypass**, cleartext traffic, MITM.
- Auth/session: token storage, biometric bypass, deep-link/URL-scheme abuse, intent injection.
- Platform: **Android** — exported activities/services/receivers/providers, intent redirection, WebView (JS interface, file access), task hijacking, content-provider SQLi, `PendingIntent` hijack, deep links/App Links, Janus, StrandHogg. **iOS** — URL scheme hijack, universal links, pasteboard, jailbreak detection bypass, `UIWebView`/`WKWebView`, IPC, keychain ACL.
- Binary protections: anti-tamper/anti-debug/jailbreak-root detection bypass, repackaging, RASP bypass.
- Backend/API: same as §2 (mobile apps are API clients).

---

## 8. Web3 / Blockchain / Smart Contracts

**Reference:** SWC Registry (EIP-1470), DASP Top 10, OWASP Smart Contract Top 10, Trail of Bits, Immunefi.

### 8.1 Smart-contract vulnerability classes
- **Reentrancy** (single-function, cross-function, cross-contract, read-only) (SWC-107).
- **Arithmetic** — integer overflow/underflow (pre-0.8 / unchecked) (SWC-101).
- **Access control** — missing/incorrect modifiers, `tx.origin` auth, unprotected init, default visibility (SWC-100/105/106).
- **Unchecked external calls / return values**, `delegatecall` to untrusted (SWC-104/112), `selfdestruct` abuse.
- **Front-running / MEV** — transaction ordering dependence, sandwich attacks (SWC-114).
- **Oracle manipulation** — price oracle / flash-loan-assisted manipulation.
- **Flash loan attacks**, economic/logic exploits, **bad randomness** (block vars) (SWC-120).
- **DoS** — unbounded loops, gas-griefing, revert-on-receive (SWC-113/128).
- **Signature** — replay, missing nonce, malleability, `ecrecover` misuse, EIP-712 issues.
- **Storage / proxy** — uninitialized proxy, storage-collision, upgradeable-contract flaws.
- Timestamp dependence (SWC-116), `tx.origin` (SWC-115), short-address, gas issues, floating pragma, outdated compiler.

### 8.2 Protocol / ecosystem
- DeFi logic (AMM, lending, staking, bridges), bridge exploits, governance/voting attacks, tokenomics abuse.
- Wallet & key management, phishing/approval drainers, signature phishing (permit/permit2).
- L1/L2 & consensus considerations, RPC node exposure, off-chain components & APIs (treat as §1/§2).
- Tools: Slither, Mythril/MythX, Echidna/Foundry fuzzing, Manticore, Securify, Semgrep, on-chain forensics.

---

## 9. OT / ICS / SCADA

**Reference:** MITRE ATT&CK for ICS (83 techniques), IEC 62443, NIST 800-82, Dragos/Claroty research. **Safety first — many techniques can damage physical processes; passive/lab only unless explicitly authorized.**

### 9.1 Targets
PLCs, RTUs, DCS, SCADA HMIs, engineering workstations, historians, safety instrumented systems (SIS), protection relays.

### 9.2 Protocol attack surface
- **Modbus (TCP/RTU):** no auth — read/write coils & registers, function-code abuse, replay.
- **DNP3, IEC 60870-5-104, IEC 61850 (MMS/GOOSE/SV), EtherNet/IP (CIP), PROFINET/PROFIBUS, S7comm (Siemens), OPC/OPC-UA, BACnet, CC-Link, HART.**
- Unauthenticated commands, packet injection/replay, GOOSE spoofing, malicious firmware/logic download.

### 9.3 ATT&CK for ICS tactics
Initial Access · Execution · Persistence · Privilege Escalation · Evasion · Discovery · Lateral Movement · Collection · Command & Control · Inhibit Response Function · Impair Process Control · Impact (manipulate/damage process, loss of safety/availability/control).

### 9.4 Techniques
- Passive discovery (SPAN/TAP, GRASSMARLIN), asset inventory, protocol dissection.
- Engineering-software & project-file analysis, PLC logic review, default/hardcoded creds, exposed HMIs (Shodan).
- IT/OT boundary review (firewalls, data diodes, jump hosts), Purdue-model segmentation testing.
- Known-CVE matching for vendor stacks (Siemens, Rockwell, Schneider, GE, ABB, Honeywell).

---

## 10. IoT / Embedded / Firmware / Hardware

**Reference:** OWASP IoT Top 10, OWASP FSTM (Firmware Security Testing Methodology), OWASP ISTG, attify.

### 10.1 OWASP IoT Top 10
Weak/guessable/hardcoded passwords · Insecure network services · Insecure ecosystem interfaces (web/API/mobile/cloud) · Lack of secure update mechanism · Use of insecure/outdated components · Insufficient privacy protection · Insecure data transfer & storage · Lack of device management · Insecure default settings · Lack of physical hardening.

### 10.2 Attack-surface layers
- **Hardware:** UART/JTAG/SWD debug ports, SPI/I2C flash dump (chip-off, flashrom, Bus Pirate), glitching/fault injection, side-channel (power/EM), bus sniffing, tamper bypass, secure-boot/Trustzone analysis.
- **Firmware:** extraction (OTA, flash dump, vendor), unpacking (binwalk), filesystem analysis, hardcoded secrets/keys/certs, backdoor accounts, weak update/signing, emulation (QEMU/Firmadyne/FAT), binary analysis & exploitation (Ghidra/radare2), CVE matching.
- **Network/radio:** see §3 + §11 (Wi-Fi/BLE/Zigbee/Z-Wave/LoRa/sub-GHz/cellular).
- **Cloud & mobile companion:** §2/§4/§7.

---

## 11. Wireless / RF

**Reference:** SANS SEC617, Penthertz, Aircrack-ng suite.

- **Wi-Fi:** WEP cracking; WPA/WPA2-PSK 4-way handshake & PMKID capture + offline crack; WPS PIN (Reaver/Bully/Pixie-Dust); WPA2-Enterprise (EAP) creds & evil-twin/RADIUS (hostapd-wpe); **WPA3** (Dragonblood, downgrade/transition attacks); deauth/disassoc, Evil Twin / Karma / MANA, rogue AP, captive-portal phishing, KRACK.
- **Bluetooth/BLE:** discovery, sniffing (Ubertooth/nRF), pairing/bonding attacks, GATT enumeration & abuse, MITM, BLE replay, BlueBorne/known CVEs, fuzzing.
- **RFID/NFC:** LF (125kHz) & HF (13.56MHz) cloning/skimming, MIFARE Classic (Crypto-1, nested/darkside, hardnested), Proxmark workflows, relay/replay, NFC app abuse.
- **Sub-GHz / other:** 433/868/915MHz replay & rolling-code (RollJam), SDR (HackRF/RTL-SDR/GNU Radio), GPS spoofing, Zigbee/Z-Wave/LoRa, keyfob/garage/IoT remotes, ADS-B, pager/POCSAG.

---

## 12. Thick Client / Desktop Applications

**Reference:** OWASP thick-client, MWR/WithSecure guidance.

- Architecture: two-tier vs three-tier, proxy-aware vs not.
- Local storage: config files, registry, INI, SQLite, memory secrets, DPAPI.
- Traffic interception: HTTP(S) proxying, non-HTTP/TCP (Echo Mirage, mitm_relay), TLS pinning.
- Binary analysis: .NET (dnSpy/ILSpy decompile & patch), Java (JD-GUI), C/C++ reversing, DLL hijacking/side-loading, insecure update.
- Injection into back-end (SQLi, command injection), authZ/authN flaws, IPC/named-pipe abuse, hardcoded secrets, weak crypto, privilege issues, anti-tamper bypass.

---

## 13. AI / LLM / ML Security

**Reference:** OWASP Top 10 for LLM Apps 2025, OWASP ML Top 10, MITRE ATLAS, NIST AI RMF.

### 13.1 OWASP LLM Top 10 (2025)
LLM01 Prompt Injection (direct & indirect) · LLM02 Sensitive Information Disclosure · LLM03 Supply Chain · LLM04 Data & Model Poisoning · LLM05 Improper Output Handling · LLM06 Excessive Agency · LLM07 System Prompt Leakage · LLM08 Vector & Embedding Weaknesses (RAG) · LLM09 Misinformation/Overreliance · LLM10 Unbounded Consumption.

### 13.2 Techniques
- **Prompt injection:** direct jailbreaks, indirect (poisoned web/docs/RAG), payload obfuscation, multi-turn, multimodal (image/audio) injection.
- **Jailbreaks:** role-play, encoding, token smuggling, many-shot, adversarial suffixes.
- **Data extraction:** system-prompt leakage, training-data extraction, membership inference, PII exfil.
- **Agent/tool abuse:** excessive agency, tool/function-calling abuse → SSRF/RCE/data access, plugin chaining.
- **RAG/vector:** embedding inversion, vector-store poisoning, retrieval manipulation.
- **Model-level (ML):** model theft/extraction, evasion/adversarial examples, model/data poisoning & backdoors, inference-cost/DoS.
- **App-layer:** insecure output handling → XSS/SQLi/RCE downstream; insecure plugin design.
- Tools: garak, PyRIT, promptfoo, Giskard.

---

## 14. DevSecOps / Supply Chain / CI-CD / Containers

**Reference:** OWASP CI/CD Top 10, SLSA, MITRE ATT&CK, Sysdig/Aqua research.

- **Source/SCM:** leaked tokens, branch-protection bypass, malicious PR/workflow injection, poisoned pipeline execution (PPE), self-hosted runner abuse.
- **CI/CD:** secrets exposure, insufficient credential hygiene, dependency confusion, build-process compromise, artifact tampering, insecure system config (Jenkins/GitLab/GitHub Actions/Argo).
- **Dependencies/packages:** typosquatting, dependency confusion, malicious packages (npm/PyPI/gem/Go), lockfile tampering, compromised maintainers.
- **Artifacts/registries:** unsigned images, registry exposure, image tampering, secrets in layers.
- **Containers (see §4.5):** Docker escape (CVE-2024-21626 runc, BuildKit), privileged containers, mounted Docker socket, capabilities (CAP_SYS_ADMIN), namespace/cgroup abuse, image vuln scanning (Trivy/Grype).
- **IaC:** Terraform/CloudFormation/Ansible/Helm misconfig (Checkov/tfsec/KICS/Terrascan), state-file secrets.
- **Secrets sprawl:** gitleaks/trufflehog across repos, history, CI logs, artifacts.

---

## 15. Social Engineering / Phishing / OSINT

**Reference:** PTES, MITRE ATT&CK (Reconnaissance/Initial Access), GoPhish/Evilginx.

- **OSINT:** employees (LinkedIn), emails & format harvesting, breach-data/credential exposure, metadata, GitHub leaks, infrastructure footprinting, dorking, social media.
- **Phishing:** spear-phishing, credential-harvesting pages, **MFA-bypass / AiTM** (Evilginx/Modlishka), malicious attachments/macros, OAuth consent phishing, QR phishing (quishing).
- **Vishing / smishing**, pretexting, impersonation.
- **Payload delivery:** macro docs, LNK/ISO/HTA, HTML smuggling, ClickOnce, container files.
- Pretext design, landing-page cloning, sender-domain spoofing/lookalike domains, SPF/DKIM/DMARC abuse.

---

## 16. Physical Security

**Reference:** PTES physical, red-team physical TTPs.

- Perimeter & entry: tailgating/piggybacking, lock picking, bypass (shimming, under-door, latch), RFID badge cloning (§11), REX/door-sensor abuse.
- Drop devices: rogue AP, implants (Raspberry Pi, LAN Turtle, Shark Jack), keystroke injection (Rubber Ducky/Bash Bunny).
- Network jack access, unattended workstations, kiosk/lock-screen bypass, BIOS/boot attacks, DMA (PCILeech), evil-maid, storage theft.
- Surveillance/alarm assessment, dumpster diving, secure-area access.

---

## 17. Red Team / C2 / Evasion / Post-Exploitation

**Reference:** MITRE ATT&CK Enterprise, OffSec PEN-300, Cobalt Strike/Sliver/Mythic.

- **Initial access:** phishing, exposed services, valid accounts, supply chain, drive-by.
- **Execution & C2:** beacon frameworks, malleable profiles, domain fronting, redirectors, DNS/HTTPS/SMB channels, traffic shaping.
- **Defense evasion:** AV/EDR bypass (unhooking, syscalls, sleep obfuscation), AMSI/ETW patching, process injection/hollowing, LOLBAS, signed-binary proxy, obfuscation, BYOVD.
- **Persistence:** registry/services/tasks/WMI/startup (Win), cron/systemd/profile (Linux), cloud/IdP persistence.
- **Privilege escalation, credential access, discovery, lateral movement** (see §5/§6).
- **Collection & exfiltration:** staging, compression/encryption, covert channels, DLP bypass.
- **Impact (assessment-safe):** ransomware-simulation, objective capture (flags, crown jewels), goal-based scenarios; purple-team detection validation.

---

## 18. Source Code Review / SAST

**Reference:** OWASP Code Review Guide, Semgrep/CodeQL.

- Manual review of auth/authz, input validation, crypto usage, secrets, deserialization, SSRF/SQLi/XSS sinks, file handling, business logic.
- Automated SAST (Semgrep, CodeQL, SonarQube), SCA/dependency audit, secret scanning.
- Taint/data-flow analysis (source→sink), language-specific anti-patterns (Java/.NET/PHP/Python/JS/Go/Ruby/C/C++/mobile).
- IaC & config review, hardcoded credentials, insecure defaults, dangerous functions.

---

## 19. Automotive / Connected Vehicle

**Reference:** ISO/SAE 21434, UNECE R155, Auto-ISAC, OWASP automotive.

- **In-vehicle networks:** CAN/CAN-FD (sniffing, replay, injection, fuzzing — can-utils/CANtact), LIN, FlexRay, Automotive Ethernet (SOME/IP, DoIP).
- **ECUs:** firmware extraction & analysis, UDS diagnostics abuse (seed-key, security access bypass), bootloader, secure-boot.
- **IVI/Infotainment & TCU:** Linux/Android stack (§7/§6), app/IPC, USB/media parsing, debug interfaces.
- **Telematics & connectivity:** cellular/Wi-Fi/BT (§11), backend APIs & mobile app (§2/§7), remote-command abuse, keyless entry/RKE relay & rolling-code (§11).
- **EV charging:** OCPP, ISO 15118 (Plug & Charge), charge-point management.

---

## 20. SAP / ERP & Enterprise Business Apps

**Reference:** Onapsis, SecurityBridge, ERPScan research, DSAG guidance.

- **Network/services:** SAProuter discovery & route abuse, SAP Gateway ACL bypass, unauthenticated **RFC** registration, Message Server, ICM/Web Dispatcher.
- **Auth:** default accounts (SAP*, DDIC, EARLYWATCH, TMSADM), weak SNC, SSO/SAML, password hashes.
- **Application:** ABAP code injection, RFC-enabled function-module abuse, directory traversal, SAP_ALL/privilege abuse, transport injection, authorization-object (SU24/PFCG) flaws.
- **Web:** SAP Fiori/UI5, NetWeaver Java/AS Java, SAP web (ICF services), known CVEs (e.g., RECON, ICMAD).
- **Database:** SAP HANA (default creds, SQL, privesc), Oracle/MSSQL backends.
- Tools: bizploit/pysap, Metasploit SAP modules, PowerSAP.

---

## 21. Mainframe (z/OS) & Legacy

**Reference:** Mainframe pentest community (Soldier of Fortran), z/OS security.

- **Recon/services:** TN3270/TSO, FTP, NJE, CICS, IMS, VTAM applications, port enumeration.
- **Auth:** RACF/ACF2/Top Secret enumeration & cracking, default/weak creds, password spraying via TSO/FTP.
- **Privilege escalation:** APF-authorized libraries, SVC abuse, surrogate/SPECIAL/OPERATIONS attributes, JCL/job submission abuse, dataset access controls.
- **Exploitation:** CICS transaction abuse, REXX/JCL execution, NJE spoofing, USS (Unix System Services) pivot.
- Tools: TShOcker, NMAP TN3270 scripts, Mainframe-focused Metasploit modules.

---

## 22. Telecom / Mobile Core / 5G

**Reference:** ENISA signalling security, GSMA, P1 Security, SigPloit.

- **SS7 (2G/3G):** location tracking, call/SMS interception, fraud, IMSI disclosure, DoS (SRI, UpdateLocation, ATI).
- **Diameter (4G/LTE):** location tracking, subscriber-data disclosure, DoS, interception (optional auth abused).
- **GTP (GTP-C/GTP-U):** session hijacking, IMSI/IP enumeration, overbilling, DoS, GTP tunnel abuse.
- **SIP/IMS/VoLTE/VoWiFi:** registration hijack, toll fraud, caller-ID spoofing, eavesdropping, fuzzing.
- **5G:** SBA/HTTP-2 interfaces, NRF/NEF abuse, network-slicing isolation, roaming (SEPP), API security; legacy interworking weaknesses.
- **RAN/device:** IMSI catchers / rogue base stations, baseband attacks, SIM/eSIM (OTA, SIM-jacker/S@T browser).
- Tools: SigPloit, Osmocom suite, srsRAN, custom fuzzers.

---

## Appendix A — Category → primary source map

| # | Category | Primary frameworks/sources |
|---|----------|----------------------------|
| 1 | Web | OWASP WSTG/Top10, PortSwigger, Bugcrowd VRT |
| 2 | API | OWASP API Top 10 2023, WSTG |
| 3 | Network/Infra | PTES, NIST 800-115, HackTricks |
| 4 | Cloud | ATT&CK Cloud, HackTricks Cloud, CIS, Pacu/ScoutSuite/Prowler |
| 5 | AD/Windows | OffSec, HackTricks, SpecterOps, PayloadsAllTheThings |
| 6 | Linux | HackTricks, GTFOBins |
| 7 | Mobile | OWASP Mobile Top 10 2024, MASVS/MASTG |
| 8 | Web3 | SWC Registry, DASP, OWASP SC Top 10 |
| 9 | OT/ICS | ATT&CK for ICS, IEC 62443, NIST 800-82 |
| 10 | IoT/Firmware | OWASP IoT Top 10, FSTM, ISTG |
| 11 | Wireless | SANS SEC617, Aircrack-ng, Penthertz |
| 12 | Thick client | OWASP thick-client |
| 13 | AI/LLM | OWASP LLM Top 10 2025, MITRE ATLAS |
| 14 | DevSecOps/Supply chain | OWASP CI/CD Top 10, SLSA |
| 15 | Social engineering | PTES, ATT&CK Recon/Initial Access |
| 16 | Physical | PTES physical |
| 17 | Red team/C2 | ATT&CK Enterprise, OffSec PEN-300 |
| 18 | Source review | OWASP Code Review Guide |
| 19 | Automotive | ISO/SAE 21434, UNECE R155, Auto-ISAC |
| 20 | SAP/ERP | Onapsis, ERPScan, SecurityBridge |
| 21 | Mainframe | z/OS security community |
| 22 | Telecom/5G | ENISA, GSMA, SigPloit |

---

*Continue to the `prompts/` folder for ready-to-use long + short prompts per category.*

---

## Appendix B — Domain-native authoritative sources (per category)

Each domain has its own source ecosystem; do not apply web-bug-bounty sources across the board. Full per-domain lists (standards, primary references, practice labs, tooling, communities) live in each `prompts/NN-*.md` file. Summary:

- **Web:** PortSwigger Web Security Academy, OWASP WSTG/Top10/ASVS, Bugcrowd VRT, HackerOne Hacktivity, PayloadsAllTheThings, HackTricks, Jason Haddix TBHM.
- **API:** OWASP API Top 10 2023, Corey Ball "Hacking APIs" + APIsec University, awesome-api-security, crAPI/VAmPI/vAPI/DVGA labs.
- **Network/Infra:** PTES, NIST 800-115, OSSTMM, HackTricks, Orange Cyberdefense mindmaps, OffSec PWK, CISA KEV.
- **Cloud:** HackTricks Cloud, Hacking the Cloud, Rhino Security Labs (Pacu, AWS/GCP IAM privesc), Wiz Cloud Threat Landscape/PEACH, NetSPI MicroBurst, lutzenfried/OffensiveCloud, flaws.cloud, CloudGoat, SANS SEC488/510/540.
- **AD/Windows:** SpecterOps (BloodHound, Certified Pre-Owned), The Hacker Recipes, ired.team, adsecurity.org, InternalAllTheThings, GOAD lab, Certipy/Rubeus.
- **Linux:** HackTricks, GTFOBins, g0tmi1k, PEASS-ng, sushant747 guide.
- **Mobile:** OWASP MASTG/MASVS/MASWE, NowSecure Academy, Mobile Hacking Lab, 8kSec, hextree.io, Corellium, Frida/Objection.
- **Web3:** SWC Registry, DASP, OWASP SC Top 10, Trail of Bits, Consensys Diligence, Immunefi (severity v2.x), Code4rena/Sherlock/Cantina reports, Solodit, Secureum, SlowMist, Rekt.news; non-EVM: Solana/Anchor, Move/Sui-Aptos guides.
- **OT/ICS:** MITRE ATT&CK for ICS, Dragos, Claroty Team82 (Evil PLC), SANS ICS515/612/613, CISA ICS advisories, IEC 62443, NIST 800-82; GRFICS/Conpot labs.
- **IoT/Firmware/HW:** OWASP IoT Top 10/FSTM/ISTG, "IoT Hacker's Handbook" (Attify), "Practical IoT Hacking", /dev/ttyS0, hardwear.io; IoTGoat/DVID labs.
- **Wireless/RF:** Aircrack-ng, SANS SEC617, EAPHammer/Wifiphisher, Penthertz, Lab401, Proxmark3 (RRG), Great Scott Gadgets.
- **Thick client:** OWASP, NetSPI thick-client series, WithSecure/MWR, Doyensec Electronegativity (Electron); DVTA lab.
- **AI/LLM:** OWASP LLM Top 10 2025/GenAI, MITRE ATLAS, NIST AI RMF, embracethered (Rehberger), Lakera Gandalf, MS PyRIT, NVIDIA garak, promptfoo.
- **DevSecOps/Supply chain:** OWASP CI/CD Top 10 (Cider/CICD-SEC) + cheat sheets, SLSA, in-toto, Sigstore, chain-bench; CICD-goat/Kubernetes Goat labs.
- **Social engineering/OSINT:** PTES, ATT&CK Recon/Initial Access, TrustedSec SET, Evilginx (Kuba Gretzky), OSINT Framework, Michael Bazzell, social-engineer.org.
- **Physical:** Deviant Ollam (Practical Lock Picking/Keys to the Kingdom), TOOOL, Red Team Alliance, redteamtools.com, PTES physical.
- **Red team/C2:** MITRE ATT&CK Enterprise, ired.team, SpecterOps, Unprotect Project, MalDev Academy/Sektor7, C2 Matrix, Caldera/Atomic Red Team; CRTO/OSEP, HTB Pro Labs/GOAD.
- **Source review:** OWASP Code Review Guide/ASVS, Semgrep, CodeQL + GitHub Security Lab, SEI CERT, "Art of Software Security Assessment".
- **Automotive:** ISO/SAE 21434, UNECE R155/R156, Auto-ISAC, "Car Hacker's Handbook" (OpenGarages), Canis Labs, Upstream/Argus reports; ICSim lab.
- **SAP/ERP:** Onapsis, SecurityBridge, RedRays, OWASP CBAS, pysap (Martin Gallo), Layer Seven; SAP Security Notes.
- **Mainframe:** Soldier of Fortran (@mainframed767), Awesome-Mainframe-Hacking, Ayoul3, Bigendian Smalls, DISA z/OS STIGs.
- **Telecom/5G:** GSMA FS.11/FS.19/FS.07, 3GPP SA3 (TS 33.501), ENISA, P1 Security, Positive Technologies, SRLabs; SigPloit, Open5GS/srsRAN/Osmocom labs.
