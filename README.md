# Hi, I'm George Kikabidze 👋

**IT & Solutions Architect | Platform Builder** — Tbilisi, Georgia 🇬🇪

I design and build **AI-voice, telephony & infrastructure platforms — end-to-end**. Every platform below is my own work at every stage: business analysis → architecture → code → security → testing → deployment → documentation. All of them run in production today.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-georgekikabidze-0A66C2?logo=linkedin&logoColor=white)](https://www.linkedin.com/in/georgekikabidze)
[![Email](https://img.shields.io/badge/Email-gkikabidze%40outlook.com-005FB8?logo=microsoftoutlook&logoColor=white)](mailto:gkikabidze@outlook.com)

> 20+ years in IT · 13+ years leading IT at [ACT](https://act-global.com), one of Georgia's leading market research organizations · AWS Solutions Architect – Associate (New Horizons training)

---

## 🚀 Platforms I've Built

> ℹ️ Source code lives in private repositories — live demos and architecture walkthroughs available on request.

### 🎙️ MIRA — Automated AI-Voice Survey Platform
`production` `20+ campaigns delivered`

Outbound IVR platform that calls thousands of respondents, asks AI-voiced questions (ElevenLabs TTS), and collects structured answers in real time. Visual questionnaire builder with conditional branching, campaign scheduler, auto-scaling call workers, REST API, multilingual (EN/KA/RU).

**Business impact:** parallel dialing contacts **500 respondents in one minute**. A survey that occupies a 50-operator call center for a month shrinks to telecom minutes plus one server — 10,000–50,000 calls/day, results in real time instead of weeks.

![PHP](https://img.shields.io/badge/PHP_8-777BB4?logo=php&logoColor=white)
![Asterisk](https://img.shields.io/badge/Asterisk_22-F68D2E?logo=asterisk&logoColor=white)
![MariaDB](https://img.shields.io/badge/MariaDB-003545?logo=mariadb&logoColor=white)
![ElevenLabs](https://img.shields.io/badge/ElevenLabs_TTS-000000)
![Swagger](https://img.shields.io/badge/REST_·_Swagger-85EA2D?logo=swagger&logoColor=black)
![systemd](https://img.shields.io/badge/systemd_workers-30D475)

---

### 🕵️ ZORRO — GDPR Phone-Number Pseudonymization System
`production` `used by banking & insurance companies`

Privacy-by-design bridge between a company's customer data and third-party call centers. Every real number is replaced with a pseudo number before it leaves the premises; dialed pseudo numbers route back through the client's PBX for real-time lookup — **the real number never leaves the server**. TOTP 2FA, immutable audit log, REST API (OpenAPI 3), 300K-number bulk imports.

**Business impact:** conceived when Georgia's Personal Data Protection Law blocked clients from sharing respondent numbers — Zorro **reopened a blocked revenue channel**. Now in production use by several insurance and banking companies in Georgia.

![PHP](https://img.shields.io/badge/PHP_8-777BB4?logo=php&logoColor=white)
![MariaDB](https://img.shields.io/badge/MariaDB-003545?logo=mariadb&logoColor=white)
![Asterisk](https://img.shields.io/badge/Asterisk_func__odbc-F68D2E?logo=asterisk&logoColor=white)
![AES](https://img.shields.io/badge/AES--256--GCM-6E56CF)
![2FA](https://img.shields.io/badge/TOTP_2FA-1F883D)
![OpenAPI](https://img.shields.io/badge/OpenAPI_3-6BA539?logo=openapiinitiative&logoColor=white)

---

### ☎️ 3OC — Call-Center-Grade Asterisk Management Platform
`production`

A FreePBX alternative purpose-built for high-volume outbound. Manages the entire PBX through **PJSIP realtime + AstDB**, so trunks, dialing strategy, routing, billing, and DNC changes apply instantly — **no reload, no dropped calls on a live predictive dialer**. WebRTC browser softphone, per-project billing, toll-fraud alerting.

**Business impact:** zero-downtime operations on live dialers; per-carrier A/B (ASR) analysis to keep the best routes; accurate per-project cost accounting for client billing; hardened against toll fraud.

![PHP](https://img.shields.io/badge/PHP_8-777BB4?logo=php&logoColor=white)
![Asterisk](https://img.shields.io/badge/Asterisk_22_PJSIP_realtime-F68D2E?logo=asterisk&logoColor=white)
![ODBC](https://img.shields.io/badge/unixODBC_·_AstDB-4479A1)
![WebRTC](https://img.shields.io/badge/WebRTC_(sip.js)_+_coturn-333333?logo=webrtc&logoColor=white)
![Security](https://img.shields.io/badge/fail2ban_·_TLS%2FSRTP-D32F2F)

---

### 🌐 GW — Nginx Gateway & DNS Automation Manager
`production`

Self-hosted control plane that turns hand-edited nginx SNI-passthrough / redirect configs into a database-managed workflow: **atomic apply with validation and rollback**, TLS certificate-expiry monitoring, full audit trail, MikroTik and Namecheap DNS sync.

**Business impact:** eliminates outage-causing manual config errors and silent certificate expiries; one auditable UI instead of SSH and config files; safe delegation of gateway changes.

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?logo=fastapi&logoColor=white)
![nginx](https://img.shields.io/badge/nginx_stream_%2F_ssl__preread-009639?logo=nginx&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?logo=sqlite&logoColor=white)
![MikroTik](https://img.shields.io/badge/MikroTik_API-293239)
![Namecheap](https://img.shields.io/badge/Namecheap_API-DE3723?logo=namecheap&logoColor=white)

---

## 🧠 Beyond the Platforms

- 🤖 Designed an **AI-enabled multilingual complaint-capture platform** concept — voice → STT in 5 languages → AI categorization & priority tagging → human-in-the-loop dashboard; presented to an international development bank
- 🗣️ Built **ACT STT** — internal multilingual transcription platform (ElevenLabs Scribe v2, EU data residency, LDAP access control, audit trails)
- 📊 **Benchmarked STT engines** (ElevenLabs, Google, Azure, Whisper) on real 8 kHz GSM telephony audio for Georgian and multilingual use cases
- 🌍 Opened ACT's regional offices **from zero** — Baku (2009) and Almaty (2014; ~20 staff + 50-seat call center) — and have managed both **remotely from Tbilisi ever since, with no local IT team**
- 🔀 Migrated production telephony to **Asterisk 22 full PJSIP realtime** — 33 carrier trunks, zero-downtime operating model
- 🛡️ **Prevention-first security** — fleet-wide encryption at rest (AIP/DLP, BitLocker, NAS) neutralizes ransomware extortion; no major incident in 13+ years
- ☁️ Hybrid **cloud↔office topologies** — DigitalOcean private networks fronted by cloud MikroTik routers, site-to-site VPN into office infrastructure
- 💻 Manage **~100 Intune / Entra ID endpoints** in a hybrid AD environment with fleet-wide GPO + PowerShell automation

## 🛠️ Tech I Work With

**Languages & Frameworks:** PHP 8 (custom MVC) · Python (FastAPI) · Bash · PowerShell · SQL
**VoIP:** Asterisk 22 (PJSIP realtime, AGI, AMI, func_odbc, AstDB) · FreePBX · WebRTC (sip.js, coturn) · SIP/TLS/SRTP · Wireshark
**AI & Voice:** ElevenLabs TTS/STT · Google/Azure/Whisper STT · multilingual voice pipelines on telephony audio
**Cloud & Virtualization:** AWS · DigitalOcean · VMware ESXi/vSphere · Debian/Ubuntu · Apache · Nginx
**Microsoft:** M365 · Intune / Entra ID · AD DS · GPO · Exchange · DLP/AIP
**Networking:** MikroTik · Ubiquiti UniFi · VLAN/802.1X · site-to-site VPN · DNS/DDNS
**Security:** GDPR pseudonymization · AES-256-GCM · TOTP 2FA · fail2ban · least-privilege design · audit logging
**Storage & Monitoring:** Synology Active Backup · ZABBIX · Seq · Frigate NVR

## 📫 Get in Touch

💼 [linkedin.com/in/georgekikabidze](https://www.linkedin.com/in/georgekikabidze) · ✉️ gkikabidze@outlook.com

*Interested in a demo or architecture walkthrough of any platform? Drop me a message.*
