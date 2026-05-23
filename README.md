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
