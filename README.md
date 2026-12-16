# SOC Incident Investigations & Phishing Triage Portfolio

Welcome to my security operations portfolio. This repository documents real-world phishing triage, email header forensics, multi-hop threat intelligence enrichment, and sandbox analysis conducted using standard Tier 1 / Tier 2 SOC workflows.

Each investigation follows a structured incident response format covering executive triage, header authentication alignment, payload deobfuscation, Indicator of Compromise (IoC) extraction, and actionable remediation.

---

## Investigation Index

| Date | Incident ID | Threat Category | Key Techniques & Evasion Observed | Verdict | Report |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **2026-12-16** | `INC-2026-001` | Credential Harvesting / Scareware Lure | DMARC/DKIM Failure, Multi-Hop Relay Infrastructure, Image-Only HTML Lure, Affiliate TDS Tracking (`act=cl`), Living off Trusted Sites (`storage.googleapis[.]com`) | **True Positive** | [View Report](./2026-12-cloud-storage-phishing/README.md) |

---

## Core Investigation Workflow & Toolset

* **Email Header & Protocol Forensics:** Manual inspection of raw MIME structures (`Quoted-Printable`), `Received-SPF` relay hops, `X-Originating-IP` extraction, and **SPF / DKIM / DMARC** alignment verification.
* **Multi-Hop Threat Intelligence Enrichment:** IP reputation and ASN ownership profiling via **AbuseIPDB** and **WHOIS** across both initial originating servers and outbound mail relays to identify malicious hosting infrastructure despite low automated confidence scores.
* **Safe URL & Payload Sandboxing:** Parameter stripping (OPSEC hygiene) and isolated behavioral detonation using **VirusTotal** and **urlscan.io** to uncover redirect chains and ephemeral cloud buckets.
* **Detection & Remediation Engineering:** IoC defanging, granular proxy/email gateway blocking recommendations (avoiding collateral disruption on shared cloud domains), and retroactive SIEM/mail-log hunting queries.

---

## Operational Security (OPSEC) Notice
All malicious URLs, domains, and IP addresses documented in this repository have been **defanged** (e.g., `hxxps://`, `[.]`) to prevent accidental execution. Personal recipient identifiers, tracking tokens, and internal routing metadata have been redacted from all artifacts and screenshots.
