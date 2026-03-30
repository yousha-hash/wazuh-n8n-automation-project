# 🔐 Automated SOC Alert Triage & Notification Pipeline

> **Wazuh SIEM** → **n8n Automation** → **Gmail + Slack**  
> Real-time threat detection with zero manual SOC analyst intervention.

![Status](https://img.shields.io/badge/Status-Complete-brightgreen)
![SIEM](https://img.shields.io/badge/SIEM-Wazuh-blue)
![Automation](https://img.shields.io/badge/Automation-n8n-orange)
![Notifications](https://img.shields.io/badge/Notifications-Gmail%20%7C%20Slack-red)
![Response Time](https://img.shields.io/badge/Detection%20to%20Alert-<3s-critical)

---

## 📌 Overview

This project implements a **fully automated, production-grade security alert notification pipeline** that bridges Wazuh SIEM's detection engine with real-time analyst communication — no dashboard monitoring required.

When Wazuh detects a threat on a monitored endpoint, it instantly POSTs the raw JSON alert to an n8n webhook. n8n processes the payload, extracts the four most critical fields, and simultaneously delivers a clean, human-readable alert to both **Gmail** and **Slack** — all within **under 3 seconds**.

---

## ⚡ Key Metrics

| Metric | Value |
|---|---|
| Detection → Notification | **< 3 seconds** |
| Notification Channels | **2 (Gmail + Slack)** |
| Human Intervention Required | **Zero** |
| Real Alerts Captured (Testing) | **4** |
| Monitored Agent | **logxhunter-VirtualBox** |

---

## 🏗️ Architecture

```
Wazuh SIEM (Ubuntu)
      │
      │  POST /webhook (JSON alert payload)
      ▼
n8n Webhook Trigger
      │
      ▼
Edit Fields (Set Node)
  - agent_name
  - rule_description
  - severity_level
  - source_ip
      │
      ├──────────────────┐
      ▼                  ▼
Gmail (Send Message)   Slack (Post Message)
SOC Analyst Inbox      #security-alerts channel
```

### n8n Node Flow

| Node | Purpose |
|---|---|
| **Webhook (POST)** | Listens for raw JSON alert POSTed by Wazuh |
| **Edit Fields (Set Node)** | Extracts 4 key fields from the raw payload |
| **Gmail – Send Message** | Emails formatted alert to the SOC analyst |
| **Slack – Post Message** | Posts alert to `#security-alerts` channel |

---

## 🚨 Alert Types Captured

| Alert Type | Rule Triggered | Severity |
|---|---|---|
| SSH Brute Force | SSH brute force attempt | Level 10 — HIGH |
| File System Change | File added to the system | Level 5 — MED |
| File Deletion | File deleted | Level 7 — MED |
| Authentication Event | Invalid user login attempt | Level 5 — MED |

---

## ⚙️ Configuration

### 1. Wazuh Integration Block (`ossec.conf`)

Add the following to `/var/ossec/etc/ossec.conf` on your Wazuh Ubuntu manager:

```xml
<integration>
  <name>custom-n8n</name>
  <hook_url>https://<your-n8n-instance>/webhook/<your-webhook-id></hook_url>
  <level>3</level>
  <alert_format>json</alert_format>
</integration>
```

> Triggers on all alerts at **level 3 and above**.

---

### 2. Custom Integration Script

Create the file `/var/ossec/integrations/custom-n8n` and grant execute permissions:

```bash
chmod +x /var/ossec/integrations/custom-n8n
```

```bash
#!/bin/bash

ALERT_FILE=$1
WEBHOOK_URL=$3

curl -s -X POST "$WEBHOOK_URL" \
  -H "Content-Type: application/json" \
  -d @"$ALERT_FILE"
```

---

### 3. n8n Webhook Endpoint

| Property | Value |
|---|---|
| Method | `POST` |
| Format | `application/json` |
| Trigger | Wazuh fires on alert level ≥ 3 |

---

### 4. Fields Extracted by Set Node

| Field Name | n8n Expression |
|---|---|
| `agent_name` | `={{ $json.body.agent.name }}` |
| `rule_description` | `={{ $json.body.rule.description }}` |
| `severity_level` | `={{ $json.body.rule.level }}` |
| `source_ip` | `={{ $json.body.data.srcip }}` |

---

## 📬 Alert Message Formats

### Gmail

```
Subject: Wazuh Alert - 10

Agent    : test-server
Rule     : SSH brute force attempt
Severity : 10
IP       : 192.168.1.100

--- This email was sent automatically with n8n ---
```

### Slack (`#security-alerts`)

```
🚨 Wazuh Alert! Agent: logxhunter-VirtualBox | Rule: File added to the system | Severity: 5 | IP: <source_ip>
Automated with this n8n workflow
```

---

## ✅ Deliverables

| Deliverable | Details | Status |
|---|---|---|
| Wazuh–n8n webhook integration | `ossec.conf` + custom script on Ubuntu | ✅ Complete |
| Unique use case workflow | 4-node pipeline: Webhook → Set → Gmail → Slack | ✅ Complete |
| Alert sent to Gmail | Real alert received with full details | ✅ Complete |
| Alert sent to Slack | 4 real alerts in `#security-alerts` | ✅ Complete |
| n8n workflow JSON exported | `My_workflow.json` attached | ✅ Complete |
| Screenshot evidence | Canvas, Gmail, Slack all captured | ✅ Complete |

---

## 🛠️ Tech Stack

- **Wazuh SIEM** — Open-source threat detection & endpoint monitoring
- **n8n** — Workflow automation platform (cloud-hosted)
- **Gmail API** — Email notification delivery
- **Slack API** — Channel-based alert posting
- **Ubuntu Server** — Wazuh manager host
- **Bash** — Custom Wazuh integration script
- **curl** — HTTP POST forwarding from Wazuh to n8n

---

## 🚀 How to Deploy

1. **Set up Wazuh** on an Ubuntu server and ensure the manager is active:
   ```bash
   sudo systemctl status wazuh-manager
   ```

2. **Create an n8n account** at [n8n.io](https://n8n.io) and import `My_workflow.json`.

3. **Copy your webhook URL** from the n8n Webhook node.

4. **Update `ossec.conf`** with the webhook URL and restart Wazuh:
   ```bash
   sudo systemctl restart wazuh-manager
   ```

5. **Deploy the custom bash script** to `/var/ossec/integrations/custom-n8n` with execute permissions.

6. **Trigger a test alert** (e.g., failed SSH login) and verify delivery in Gmail and Slack.

---

## 📁 Repository Structure

```
├── README.md
├── My_workflow.json          # Importable n8n workflow
├── custom-n8n                # Wazuh custom integration bash script
├── ossec-integration.xml     # Integration block snippet for ossec.conf
└── screenshots/
    ├── n8n-canvas.png
    ├── gmail-alert.png
    └── slack-alerts.png
```

---

## 👤 Author

**Yousha Kamal**  
SOC Intern — ITSOLERA PVT. LTD | Team Gamma  
Task #05 — n8n Integration | March 2026

---

> *This project is part of the ITSOLERA SOC Internship Program. For internal use only.*
