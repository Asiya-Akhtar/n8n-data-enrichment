# n8n: Google Sheet → Enrichment (Genderize/Nationalize/Agify) → Email

[![Status](https://img.shields.io/badge/status-stable-brightgreen)](#)
[![n8n](https://img.shields.io/badge/automation-n8n-blue)](#)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](#license)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-orange.svg)](#contributing)

Automate enrichment of people data from a Google Sheet using **genderize.io**, **nationalize.io**, and **agify.io**, write results back to the sheet, summarize with an LLM, and **email the results**—all in one n8n workflow.

---

## ✨ Features

- Read rows from Google Sheets  
- Enrich each name via `genderize.io`, `nationalize.io`, `agify.io`  
- Append or update rows with new attributes  
- Optional “Message a Model” summary step  
- Send a results email via Gmail  
- No secrets in repo (use n8n Credentials)

---

## 🗂 Dataset (example)

Your sheet can look like this (see `docs/images/sheet.png`).

---

## 🧩 Workflow Overview

![Workflow](C:\Users\dell\Downloads\n8n-first-workflow-starter)
![Sheet](C:\Users\dell\Downloads\n8n-first-workflow-starter)

**Nodes:**
1. **Read Google Sheet** → rows  
2. **HTTP** → `genderize.io`  
3. **HTTP** → `nationalize.io`  
4. **HTTP** → `agify.io`  
5. **Append/Update Google Sheet**  
6. **Message a Model** (optional summary)  
7. **Gmail** → send summary email

---

## 📦 Repository Layout

```
.
├─ workflow/
│  └─ export.json          # n8n export (import this into n8n)
├─ docs/
│  └─ images/
│     ├─ sheet.png
│     └─ workflow.png
├─ .gitignore
└─ README.md
```

---

## ✅ Prerequisites

- n8n (self-hosted or desktop)
- Google account with:
  - a Google Sheet (and access for your n8n credentials)
  - Gmail API access (if sending email)

Public endpoints used:
- `https://api.genderize.io?name=<NAME>`
- `https://api.nationalize.io?name=<NAME>`
- `https://api.agify.io?name=<NAME>`

---

## ▶️ Quick Start (Import)

1. In n8n: **Workflow menu → Import from File**  
2. Select `workflow/export.json`  
3. Configure credentials for Google Sheets & Gmail  
4. Update node fields (sheet id, tab, recipients)  
5. **Execute Workflow**

---

## 📜 License

MIT
