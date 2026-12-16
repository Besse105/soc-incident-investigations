# SOC Incident Investigations & Phishing Triage Portfolio

Welcome to my security operations portfolio. This repository documents real-world phishing triage, email header forensics, threat intelligence enrichment, and sandbox analysis conducted using standard Tier 1 / Tier 2 SOC workflows.

Each investigation follows a structured incident response format covering executive triage, header authentication alignment, payload deobfuscation, Indicator of Compromise (IoC) extraction, and actionable remediation.

---

## Investigation Index

| Date | Incident ID | Threat Category | Key Techniques & Evasion Observed | Verdict | Report |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **2026-12-16** | `INC-2026-001` | Credential Harvesting / Scareware Lure | DMARC/DKIM Failure, Image-Only HTML Lure, Affiliate TDS Tracking (`act=cl`), Living off Trusted Sites (`storage.googleapis[.]com`) | **True Positive** | [View Report](./2026-12-cloud-storage-phishing/README.md) |

---

## Core Investigation Workflow & Toolset

* **Email Header & Protocol Forensics:** Manual inspection of raw MIME structures (`Quoted-Printable` / `Base64`), `Received` routing paths, `X-Originating-IP` extraction, and **SPF / DKIM / DMARC** alignment verification.
* **Threat Intelligence & Infrastructure Enrichment:** IP reputation and ASN ownership profiling via **AbuseIPDB** and **WHOIS** to identify malicious hosting infrastructure despite low automated confidence scores.
* **Safe URL & Payload Sandboxing:** Parameter stripping (OPSEC hygiene) and isolated behavioral detonation using **VirusTotal** and **urlscan.io** to uncover redirect chains and ephemeral cloud buckets.
* **Detection & Remediation Engineering:** IoC defanging, granular proxy/email gateway blocking recommendations (avoiding collateral disruption on shared cloud domains), and retroactive SIEM/mail-log hunting queries.

---

## Operational Security (OPSEC) Notice
All malicious URLs, domains, and IP addresses documented in this repository have been **defanged** (e.g., `hxxps://`, `[.]`) to prevent accidental execution. Personal recipient identifiers, tracking tokens, and internal routing metadata have been redacted from all artifacts and screenshots.



# SOC Incident Investigation Report: Evasive "Cloud Storage Full" Phishing Campaign

## 1. Executive Summary
* **Incident ID:** INC-2026-001
* **Date & Time Detected:** December 16, 2026 (SGT)
* **Classification / Verdict:** True Positive — Phishing (Credential Harvesting / Scareware Lure)
* **Severity:** Low (Quarantined automatically in Spam; zero user interaction)
* **Summary:** During a proactive threat-hunting review of quarantined spam, a suspicious email utilizing a high-urgency red siren emoji (`🚨`) in the subject line and a fake "Cloud Storage Full" scare lure was triaged. Multi-layered forensic analysis confirmed a malicious phishing campaign leveraging email authentication spoofing (failed DKIM/DMARC), an image-only HTML payload to evade text-based spam filters, a Turkish hosting provider IP flagged on AbuseIPDB, and a **Living off Trusted Sites (LoTS)** HTML redirector hosted on Google Cloud Storage (`storage.googleapis[.]com`).

---

## 2. Email Metadata & Header Forensics
* **Subject Line:** `🚨 Storage 100% Used Free Up Space`
* **Display From:** `[Redacted - Recipient's Full Name] <alert-322-1004466@osuyk[.]kip>`
* **Return-Path:** `<322-1004466@sb067.oasiscleaning.biz[.]id>`
* **Authentication Results:** 
  * **SPF:** `PASS` (Authorized for the sending server's envelope domain)
  * **DKIM:** `FAIL`
  * **DMARC:** `FAIL`
* **Originating IP (`X-Originating-IP`):** `217.18.210[.]147` (Initial Sender — Hosting Dunyam, Turkey)
* **Delivering Relay IP (`Received-SPF client-ip`):** `5.196.190[.]81` (Outbound Mail Relay — Flagged on AbuseIPDB)

* **Forensic Takeaway:** While SPF passed for the underlying sending infrastructure, both **DKIM and DMARC failed**, proving the message lacked cryptographic integrity and failed domain alignment with the spoofed brand identity.
<img width="907" height="304" alt="image" src="https://github.com/user-attachments/assets/f78accee-7955-40e2-ac4c-14e70e99b276" />
<img width="1039" height="18" alt="image" src="https://github.com/user-attachments/assets/f4f651e8-b916-4001-af09-e8a425479e51" />


---

## 3. Technical Investigation & Threat Intelligence

### Step 1: Multi-Hop Sender Infrastructure Reputation (AbuseIPDB)
* **Initial Originating IP (`217.18.210[.]147`):** Querying the `X-Originating-IP` on **AbuseIPDB** identified the hosting provider as **HOSTING DUNYAM BILISIM TEKNOLOJILERI TICARET LIMITED SIRKETI** (Turkey), holding a **9% Abuse Confidence Score** with community reports explicitly flagging it for scam and virus email distribution.
* **Delivering Relay IP (`5.196.190[.]81`):** Querying the Google-verified `Received-SPF` relay IP revealed a **20% Abuse Confidence Score** with recent community defender reports confirming malicious email/spam activity.
* **Corroboration:** Correlating both hops confirms a multi-server phishing relay chain. Despite both IPs holding modest percentage scores (9% and 20%), qualitative community intelligence across both infrastructure nodes confirmed active scam operations—demonstrating why analysts must inspect defender comments rather than filtering solely on high percentage thresholds.

<img width="574" height="528" alt="image" src="https://github.com/user-attachments/assets/db36b7d6-aa0d-48fa-8508-527f1c9cd31a" />

<img width="1727" height="802" alt="Screenshot 2026-12-16 170327" src="https://github.com/user-attachments/assets/1c336dc9-0dbc-456a-b460-0a73f1ade020" />

<img width="569" height="502" alt="image" src="https://github.com/user-attachments/assets/2e5eff0a-dcb3-40c1-879d-c9b0c5e6e72c" />

<img width="1704" height="861" alt="image" src="https://github.com/user-attachments/assets/83dcf3e8-89d6-43ff-8f17-687ddf6c082e" />





### Step 2: Social Engineering & Evasion Analysis (Image-Only Lure)
* **Findings:** The email used a visual urgency trigger (`🚨`) in the subject line paired with an image-based "Cloud Storage Full" warning designed to panic the recipient into clicking immediately. The message contained zero plain-text links or attachments; instead, hovering over any part of the embedded image turned the cursor into a clickable link pointer.
* **Evasion & Obfuscation Purpose:** Embedding all urgency keywords ("cloud storage full," "action required") inside a static image file prevents traditional text-scanning email filters from flagging the message body. Additionally, raw MIME inspection (`quoted-printable` encoding) obfuscated standard plain-text `<a href=>` searches, requiring safe browser/right-click link extraction to uncover the destination URL.
* <img width="530" height="748" alt="image" src="https://github.com/user-attachments/assets/accc9712-aec1-4f34-994c-2202c1fc5d04" />



### Step 3: URL Anatomy & Affiliate Campaign Attribution
* **Findings:** Safely extracting the underlying hyperlink via right-click inspection revealed an `.html` file hosted on `storage.googleapis[.]com`, appended with an affiliate/Traffic Distribution System (TDS) query string:
  * `act=cl` (Action = Click event logging)
  * `uid=` & `pid=` (Unique recipient identifiers mapping clicks back to the target email)
  * `cid=`, `ofid=`, & `lid=` (Campaign, Offer, and Mailing List identifiers)
* **OPSEC Hygiene:** All unique tracking parameters (`?act=cl...`) were stripped prior to public sandbox submission so the threat actor's analytics server would not register an active click tied to the recipient's `uid`/`pid`.

### Step 4: Sandbox Detonation & LoTS Evasion (VirusTotal & urlscan.io)
* **VirusTotal Verdict (False Negative):** Scanning the stripped URL yielded **0 detections ("Clean")**. Because `storage.googleapis[.]com` is legitimate Google Cloud infrastructure (Cisco Umbrella Rank 218), automated domain-reputation tools do not blacklist the root domain.
* **urlscan.io Behavioral Analysis:** Submitting the specific bucket path (`hxxps://storage.googleapis[.]com/manesiwd/manesiwd.html`) to **urlscan.io** returned a Google Cloud XML `NoSuchKey` (HTTP 404) response.
* **Analytic Conclusion:** Serving a malicious `.html` redirector from a public cloud bucket is a classic **Living off Trusted Sites (LoTS)** technique used to inherit Google's SSL certificate and domain reputation. The `NoSuchKey` error confirms **ephemeral infrastructure rotation** (the attacker purged the HTML file after the email blast, or Google's Trust & Safety team took it down) and/or parameter-gated redirection requiring valid `uid`/`ofid` values to execute.
<img width="1837" height="871" alt="image" src="https://github.com/user-attachments/assets/94364027-347b-40aa-a653-35eb68f4bfa4" />

<img width="1222" height="246" alt="image" src="https://github.com/user-attachments/assets/29deb89e-6d49-45d1-8603-e12deabbebb7" />



---

## 4. Indicators of Compromise (IoCs)
*(All indicators defanged to prevent accidental execution)*

| Indicator Type | Defanged Value | Context / Role |
| :--- | :--- | :--- |
| **Originating IP** | `217.18.210[.]147` | Initial sender IP (`X-Originating-IP`) hosted on Hosting Dunyam (Turkey) — 9% AbuseIPDB |
| **Delivering Relay IP** | `5.196.190[.]81` | Outbound mail relay (`Received-SPF client-ip`) — 20% AbuseIPDB |
| **Sender Domain** | `322-1004466@sb067.oasiscleaning.biz[.]id` | Envelope sender / Return-Path domain |
| **Redirector URL** | `hxxps://storage.googleapis[.]com/manesiwd/manesiwd.html` | Abused Google Cloud Storage HTML redirector (LoTS) |


---

## 5. Recommended Remediation & SOC Actions
1. **Granular Blocking (Preventing Business Disruption):** Block both the originating IP (`217.18.210[.]147`) and the delivering relay IP (`5.196.190[.]81`), along with the envelope sender domain and the **specific bucket path** (`storage.googleapis[.]com/manesiwd/`), at the Secure Email Gateway (SEG) and web proxy. **Do not** block the root domain `storage.googleapis[.]com`, as doing so would break legitimate enterprise cloud applications.
2. **SIEM & Email Gateway Hunt:** Query mail logs over the past 7 days for any other internal users who received emails originating from `217.18.210[.]147` or `5.196.190[.]81`, shared the same subject line pattern, or contained links matching `storage.googleapis[.]com/manesiwd/`.

3. **Proxy & Endpoint Verification:** Search web proxy and DNS logs for any outbound requests to the specific `.html` bucket URL. If any user clicked the link prior to takedown, immediately revoke active session tokens and enforce a password + MFA reset.

---

## 6. Analyst Lessons Learned
* **Low Abuse Scores Still Warrant Inspection:** A 9% AbuseIPDB score can easily be overlooked by automated triage rules, yet qualitative community comments confirmed active scam activity.
* **Automated "Clean" Verdicts Are Not Proof of Safety:** Combining header alignment checks (DMARC/DKIM failure), URL parameter forensics (`act=cl`, `uid=`), and cloud-abuse awareness (*Living off Trusted Sites*) allows a Tier 1 analyst to prove malicious intent even after an ephemeral payload goes offline (`NoSuchKey`).
