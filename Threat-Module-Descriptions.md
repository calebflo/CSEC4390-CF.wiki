# Threat Module Descriptions

All 9 modules follow the same structure: stat cards, streaming terminal simulation, Defended Mode toggle, and a 5-point Defense Playbook. Each simulation targets FinsecCorp specifically.

---

## Module 01 — AI Phishing Lab
**Severity:** CRITICAL | **MITRE:** T1566 | **Route:** `/m01`

LLM-generated spear-phishing campaign targeting FinsecCorp employees using harvested OSINT. Demonstrates how AI lowers the barrier to hyper-personalized phishing at scale.

| Stat | Value |
|------|-------|
| Bypass Rate (No Controls) | 91% |
| Avg Time to Click | 14 min |
| Exposed Users | 847 |

**Key attack steps:** LinkedIn OSINT harvest → LLM email generation → EvilProxy AiTM relay → OAuth token capture → $1.2M fraudulent wire

**Defense playbook:** FIDO2 hardware keys, SEG with HTML smuggling detection, DNS RPZ blocking, UEBA OAuth anomaly detection, KnowBe4 simulation

---

## Module 02 — Prompt Injection
**Severity:** CRITICAL | **MITRE:** OWASP LLM01 | **Route:** `/m02`

Direct and indirect prompt injection attacks against FinsecCorp's GPT-4o-powered customer service agent. Covers jailbreaks, PDF-based indirect injection, and tool call abuse.

| Stat | Value |
|------|-------|
| Injection Success (No Guard) | 78% |
| Avg Exfil Records/Session | 3,200 |
| Time to First Bypass | ~4 min |

**Key attack steps:** System prompt mapping → jailbreak injection → indirect PDF injection → /api/admin/export tool call → PII exfil

**Defense playbook:** Llama Guard input/output guardrails, allowlist-based tool access, document sanitizer, LLM interaction logging, SIEM anomaly alerting

---

## Module 03 — Ransomware Chain
**Severity:** CRITICAL | **MITRE:** T1486 | **Route:** `/m03`

8-step BlackCat/ALPHV ransomware kill chain from initial macro execution to full FinsecCorp encryption. Covers the complete dwell-time lifecycle including backup destruction.

| Stat | Value |
|------|-------|
| Avg Dwell Time (No EDR) | 21 days |
| Ransom Demand | $4.8M |
| Systems Encrypted | 859 |

**Key attack steps:** Malicious macro → Cobalt Strike C2 → pass-the-hash lateral movement → VSS deletion → ChaCha20 encryption

**Defense playbook:** ASR macro blocking rules, EDR behavioral detection, LAPS, immutable 3-2-1 backups, network microsegmentation

---

## Module 04 — Identity Threats
**Severity:** HIGH | **MITRE:** T1539 | **Route:** `/m04`

Session hijacking, infostealer deployment, AiTM proxy interception, and AI deepfake social engineering targeting FinsecCorp executives.

| Stat | Value |
|------|-------|
| Identity Attack Success | 83% |
| Session Cookies Stolen | 142 |
| AiTM Accounts Captured | 14 |

**Key attack steps:** RedLine infostealer → Okta session replay → Evilginx2 AiTM → deepfake CFO voice call → CFO-level data exfil

**Defense playbook:** Token binding, Continuous Access Evaluation, helpdesk video verification SOP, Reality Defender deepfake detection, PIM just-in-time access

---

## Module 05 — Supply Chain
**Severity:** HIGH | **MITRE:** T1195 | **Route:** `/m05`

npm dependency poisoning and Log4Shell exploitation (CVE-2022-44228) through FinsecCorp's CI/CD pipeline. Demonstrates how a single poisoned package reaches all 14 microservices.

| Stat | Value |
|------|-------|
| Dependencies Mapped | 1,847 |
| High/Critical CVEs | 23 |
| Partners at Risk | 3 |

**Key attack steps:** SBOM analysis → maintainer social engineering → npm postinstall payload → Log4Shell JNDI callback → core banking API pivot

**Defense playbook:** SBOM generation, Sigstore package signing, Snyk/Dependabot scanning, egress JNDI filtering, mTLS SPIFFE workload identity

---

## Module 06 — IoT Attack Mapper
**Severity:** HIGH | **MITRE:** T1078 | **Route:** `/m06`

8-branch IoT device compromise at FinsecCorp HQ. Entry via Hikvision lobby camera CVE to corporate LAN via ARP spoofing.

| Stat | Value |
|------|-------|
| Exposed IoT Devices | 8 |
| Default Credential Devices | 3 |
| Exploitable CVEs | 5 |

**Key attack steps:** Shodan scan → Hikvision CVE-2021-36260 RCE → VLAN ARP spoof → printer default creds → malicious firmware persistence

**Defense playbook:** IoT VLAN isolation, ASM continuous scanning, firmware integrity verification, default credential enforcement, OT/ICS firewall

---

## Module 07 — Smart Home Pivot
**Severity:** CRITICAL | **MITRE:** T1133 | **Route:** `/m07`

CISO home network compromise via Eero router CVE, pivoting through stolen VPN certificate into FinsecCorp corporate systems. Demonstrates the personal attack surface of remote executives.

| Stat | Value |
|------|-------|
| Home IoT Entry Points | 6 |
| Lateral Move Time | ~22 min |
| Data Exfiltrated | 3.4 GB |

**Key attack steps:** CISO OSINT → Eero CVE-2023-3079 → VPN cert keychain extraction → device fingerprint cloning → CISO-level corporate access

**Defense playbook:** FIDO2 VPN requirement, MDM device compliance, UEBA impossible travel alerts, executive home network audit program, ZTNA

---

## Module 08 — Wearable Biometrics
**Severity:** HIGH | **MITRE:** T1040 | **Route:** `/m08`

BLE beacon interception, Garmin cloud breach, and dark web sale of FinsecCorp employee biometric data. Covers the intelligence value of health metrics for financial adversaries.

| Stat | Value |
|------|-------|
| Employees Tracked via BLE | 847 |
| Biometric Records Leaked | 1.2M |
| Dark Web Price/Record | $0.87 |

**Key attack steps:** Ubertooth BLE passive sniff → Garmin API credential stuffing → 1.2M record breach → executive stress/M&A correlation → dark web listing

**Defense playbook:** BYOD wearable policy, Kismet BLE scanning detection, third-party vendor risk assessment, dark web monitoring, executive awareness training

---

## Module 09 — Agentic AI
**Severity:** CRITICAL | **MITRE:** OWASP LLM08 | **Route:** `/m09`

Multi-step AI agent hijacking via indirect prompt injection. The attack causes FinsecCorp's customer service agent to spawn sub-agents, escalate permissions, and exfiltrate 18,000 customer records over 6 hours undetected.

| Stat | Value |
|------|-------|
| Undetected Operation | 6 hours |
| Records Exfiltrated | 18,000 |
| Tools Hijacked | 4 |

**Key attack steps:** Ticket-embedded injection → agent persona hijack → Salesforce permission escalation → sub-agent spawn → PII exfil + cover tracks

**Defense playbook:** Human-in-the-loop write approvals, indirect injection sanitization, agent goal deviation monitoring, least-privilege tool access, immutable audit trail