# Lab 5 — Signature-Based vs Behavioral (Threshold) Detection  
### Phishing → Valid Login → Data Exfiltration → Wazuh Detection Engineering

---

## 🎯 Objective

Demonstrate why **default signature-based detection** can miss realistic attacks
(valid credentials + normal HTTP traffic) and how detection engineering fixes it.

This lab simulates:

1. Phishing credential theft
2. Valid login using stolen credentials
3. Large file download (data exfiltration)
4. No alert under default configuration
5. Custom rule creation
6. Behavioral detection (frequency-based)
7. Successful alert generation in Wazuh

---

## 🧠 Detection Concept

| Stage | Detection Type | Result |
|-------|----------------|--------|
| Web brute-force | Default signature rules | ❌ No alert |
| Valid login (stolen creds) | Default signature rules | ❌ No alert |
| Large file download | Custom signature rule | ✅ Alert |
| Repeated downloads (3x/2m) | Behavioral threshold rule | ✅ Exfiltration alert |


---

## 🖥️ Lab Architecture

- **soc01** — Wazuh Manager + Dashboard  
- **web01** — Apache victim server + Wazuh Agent  
- **kali** — Attacker + phishing server  

Networks:

- `192.168.110.0/24` — SOC / Management  
- `192.168.220.0/24` — External / Attacker  

`web01` is dual-homed (two NICs) on SOC and external networks.


See: `docs/architecture.md`

---

## 🔄 Log Pipeline (End-to-End)

Apache access.log
↓
Wazuh Agent (web01)
↓
Wazuh Manager (soc01)
↓
archives.json
↓
Custom Rules Engine
↓
alerts.json
↓
Dashboard


Pipeline validation was performed at every layer.

---

## 🔎 Phase 1 — Infrastructure Setup

- Apache portal created
- 50MB test file deployed
- Wazuh agent configured to monitor Apache logs
- Manager confirmed receiving archives

Evidence:  
`evidence/01_infrastructure/`

---

## 🚨 Phase 2 — Attack Under Default Detection

Attack chain:

1. Phishing server captures credentials
2. Attacker logs in with valid credentials
3. Large file download performed
4. Logs appear in archives
5. ❌ No alert triggered in dashboard

Evidence:  
`evidence/02_attack_phase_default_detection/`

This demonstrates:

> Valid credentials + normal HTTP traffic ≠ detected threat

Default configuration did not detect:
- Credential abuse
- Data exfiltration
- Repeated downloads

---

### 🔐 Web Login Brute-Force Test (Hydra)
This corresponds to the "Web brute-force → Default signature rules → ❌ No alert" stage shown in the detection concept table.

An HTTP brute-force attack was executed against `/portal/login.php` using Hydra.

- Multiple POST attempts observed in Apache access.log
- Logs successfully ingested into archives.json
- wazuh-logtest confirmed: **No rule matched**
- Dashboard showed: **No alert generated**

This demonstrates a key limitation of signature-based detection:

> Custom web applications without predefined rules are invisible to default rule sets.


## 🛠 Phase 3 — Detection Engineering

Custom rule file created:

/var/ossec/etc/rules/apache_portal_rules.xml


### Rule 100910
Detect access to `/portal/50mbfile.bin`

### Rule 100913
Re-alert suppressed wget events (built-in rule 31511 level 0)

### Rule 100911
Behavior-based:
- 3 downloads
- within 120 seconds
- triggers exfiltration alert (level 12)

Note: This is a threshold-based behavioral heuristic, not machine-learning anomaly detection.

Evidence:  
`evidence/03_detection_engineering/`

---

## ✅ Final Result

Dashboard shows:

- Large file download alerts (level 8)
- Re-alerted suppressed wget events
- Behavioral exfiltration alert (level 12)

This proves:

> Default configuration ≠ Detection coverage  
> Detection engineering converts raw telemetry into actionable security signals.

---

## 📂 Repository Structure

lab5-rule-vs-behavioral/
│
├── docs/
│ ├── architecture.md
│ ├── timeline.md
│ ├── detection-engineering-notes.md
│ └── config-changes.md
│
├── evidence/
│ ├── 01_infrastructure/
│ ├── 02_attack_phase_default_detection/
│ └── 03_detection_engineering/
│
├── README.md
└── .gitignore


---

## 🧪 Tools Used

- Wazuh 4.x
- Apache2
- PHP
- Kali Linux
- Custom Wazuh rules
- wazuh-logtest

---

## 📚 Key Takeaways

- Signature-based detection depends on known patterns
- Custom web applications require detection engineering
- Suppressed rules (level 0) can hide meaningful signals
- Behavioral threshold rules help detect abuse patterns
- Default configuration ≠ detection coverage
- Detection engineering is a core SOC competency

---

## 🧠 SOC Reflection

This lab demonstrates that log collection alone does not equal detection.

Without tuned rules:
- Credential abuse
- Brute-force attempts
- Data exfiltration

can appear as normal traffic.

Detection engineering transforms raw logs into actionable security events.


## 👨‍💻 Author

Peter Kurzhala  
Junior SOC Analyst Lab Series

