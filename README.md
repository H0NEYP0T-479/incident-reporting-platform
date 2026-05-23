<div align="center">

# 🚨 Real-Time Incident Reporting & Escalation Platform

![AWS](https://img.shields.io/badge/AWS-Cloud-orange?style=for-the-badge&logo=amazon-aws)
![Python](https://img.shields.io/badge/Python-3.12-blue?style=for-the-badge&logo=python)
![HTML](https://img.shields.io/badge/Frontend-HTML%2FCSS%2FJS-yellow?style=for-the-badge&logo=html5)
![Status](https://img.shields.io/badge/Status-Live-brightgreen?style=for-the-badge)

> A fully serverless cloud-based incident reporting and escalation system built on AWS — reports incidents in real-time, auto-classifies severity, and instantly alerts response teams via email.

</div>

---

## 📌 Project Overview

This platform allows users to report incidents which are then:
- **Auto-classified** by priority (Low / Medium / High / Critical)
- **Stored** securely in the cloud
- **Escalated** to response teams via real-time email alerts
- **Tracked** with unique incident IDs

---

## ⚙️ AWS Services Used

| Service | Purpose |
|--------|---------|
| **AWS Lambda** | Serverless backend — classifies & processes incidents |
| **Amazon API Gateway** | REST API endpoint for form submission |
| **Amazon SNS** | Real-time email alerts to response teams |
| **Amazon RDS** | PostgreSQL database for incident records |
| **Amazon S3** | Evidence file storage |
| **AWS IAM** | Role-based access control |

---

## 🚀 Features

- ✅ Incident submission form (Title, Type, Severity, Location, Reporter)
- ✅ Auto priority classification using keyword detection
- ✅ Real-time email alerts via Amazon SNS
- ✅ Separate alert channels for normal & critical incidents
- ✅ Unique Incident ID generation
- ✅ Fully serverless — no server management needed
- ✅ CORS-enabled REST API

---

## 🔁 How It Works

```
User fills form
      ↓
API Gateway receives POST request
      ↓
Lambda classifies incident priority
      ↓
SNS sends real-time email alert
      ↓
Response team gets notified instantly
```

---

## 📂 Project Structure

```
incident-reporting-platform/
├── index.html        # Frontend form
└── README.md         # Project documentation
```

---

## 🛠️ Tech Stack

- **Frontend:** HTML, CSS, JavaScript
- **Backend:** Python 3.12 (AWS Lambda)
- **Cloud:** Amazon Web Services (AWS)
- **API:** REST via API Gateway
- **Notifications:** Amazon SNS (Email)

---

## 🖼️ Platform Preview

> Incident reporting form with real-time priority classification and instant email alerts to response teams.

---

## 🌐 Architecture Diagram

```
┌─────────────┐     ┌─────────────────┐     ┌──────────────┐
│  HTML Form  │────▶│  API Gateway    │────▶│   Lambda     │
│  (Frontend) │     │  POST /submit   │     │  (Python)    │
└─────────────┘     └─────────────────┘     └──────┬───────┘
                                                   │
                              ┌────────────────────┤
                              │                    │
                    ┌─────────▼──────┐   ┌─────────▼──────┐
                    │  Amazon SNS    │   │  Amazon RDS     │
                    │  Email Alert   │   │  PostgreSQL DB  │
                    └────────────────┘   └────────────────┘
```

---

## 📊 Priority Classification Logic

| Severity | Keywords Detected | Priority |
|----------|------------------|----------|
| Critical | fire, explosion, flood, attack, breach | 🔴 Critical |
| High | High severity selected | 🟠 High |
| Medium | Medium severity selected | 🟡 Medium |
| Low | Default | 🟢 Low |

---

## 🔧 Setup & Deployment

### AWS Services Required
1. **Lambda** — Deploy `lambda_function.py`
2. **API Gateway** — Create HTTP API with POST route
3. **SNS** — Create `incident-alerts` and `incident-critical` topics
4. **RDS** — PostgreSQL instance
5. **S3** — Evidence storage bucket
6. **IAM** — Role with SNS, RDS, S3 permissions

### Frontend Setup
```bash
git clone https://github.com/H0NEYP0T-479/incident-reporting-platform.git
cd incident-reporting-platform
# Open index.html in browser
```

---

## 👨‍💻 Developer

**Shoaib Rafiq**
- 🎓 BSCS Student @ Lahore Garrison University (FA-23-BSCS-479)
- 💻 GitHub: [@H0NEYP0T-479](https://github.com/H0NEYP0T-479)
- 📧 shoaibmayo0479@gmail.com

---

<div align="center">

⭐ **Star this repo if you found it useful!**

Made with ❤️ using AWS Cloud Services

</div>
