# PhishGuard-Agent
AI-powered phishing email detection system with human-in-the-loop learning

# 🛡️ PhishGuard-Agent

**AI-powered phishing email detection system with human-in-the-loop learning**

[![Python](https://img.shields.io/badge/Python-3.10+-blue.svg)](https://www.python.org/)
[![n8n](https://img.shields.io/badge/n8n-Automation-orange.svg)](https://n8n.io/)
[![DeepSeek](https://img.shields.io/badge/LLM-DeepSeek-green.svg)](https://deepseek.com/)
[![License](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

---

## 📌 Overview

PhishGuard-Agent is an **AI-driven phishing email detection system** that combines:
- ✅ **Large Language Model (LLM)** analysis for intelligent email evaluation
- ✅ **Confidence-based scoring** (0–1 scale) instead of binary classification
- ✅ **Explainable AI outputs** with reasoning, suspicious elements, and safety suggestions
- ✅ **Human-in-the-loop** feedback mechanism for continuous learning
- ✅ **Workflow automation** using n8n for seamless email processing

The system automatically ingests emails from Gmail, analyses them using a DeepSeek LLM, and routes them based on confidence thresholds. Uncertain cases are sent to the user for review, and feedback is logged to improve future detections.

---

## 🚀 Key Features

| Feature | Description |
|---------|-------------|
| **Confidence Scoring** | 0–1 scale instead of binary (phishing/legitimate) |
| **Explainable AI** | Provides reasoning, suspicious elements, and safety suggestions |
| **Three-Tier Routing** | Confidence ≥0.8 → Legitimate; ≤0.2 → Phishing; 0.2–0.8 → User Review |
| **Human-in-the-Loop** | User feedback is captured and used for adaptive learning |
| **Continuous Learning** | Feedback logged in Google Sheets to refine future analyses |
| **Workflow Automation** | Built on n8n for modular, scalable, and maintainable pipelines |

---

## 🧠 How It Works

### Architecture Diagram
Gmail Trigger → Extract Email → Load Phishing Samples → AI Detection → Parse AI Output → Confidence-Based Routing → (Legitimate / Phishing / User Review)
↓
User Feedback → Google Sheets Logging

text

### Workflow Steps

1. **Email Ingestion** – New emails are fetched from Gmail via n8n's Gmail Trigger node.
2. **Preprocessing** – Email parts (sender, subject, body, links, attachments) are extracted.
3. **Dataset Integration** – Known phishing samples are loaded from a GitHub-hosted JSON file.
4. **AI Analysis** – A DeepSeek LLM analyses the email and returns:
   - Confidence score (0–1)
   - List of suspicious elements
   - Reasoning explanation
   - Actionable safety suggestion
5. **Decision Routing** – Based on the confidence score:
   - **≥0.8** → Mark as Legitimate
   - **≤0.2** → Mark as Phishing (move to spam)
   - **0.2–0.8** → Send to user for review
6. **Feedback & Learning** – User reviews are logged in Google Sheets, enabling adaptive improvements.

---

## 🛠️ Tech Stack

| Component | Technology |
|-----------|------------|
| **Automation** | n8n Workflow Automation |
| **AI/LLM** | DeepSeek Chat Model |
| **Email Ingestion** | Gmail API |
| **Data Logging** | Google Sheets API |
| **Dataset Hosting** | GitHub (JSON format) |
| **Programming** | Python (for AI processing) |

---

## 📁 Repository Structure
PhishGuard-Agent/
├── phishguard_workflow.json # n8n workflow export
├── phishingSamples.json # Phishing dataset (hosted on GitHub)
├── README.md # Project documentation
└── LICENSE # MIT License

text

---

## 📊 Evaluation Results

The system was tested on a dataset of 50 emails (30 legitimate, 20 phishing):

| Metric | Result |
|--------|--------|
| Overall Accuracy | 96% (after user corrections) |
| False Positives | 4 out of 30 legitimate emails |
| False Negatives | 1 out of 20 phishing emails |
| User Review Cases | 6 out of 50 emails |

**Key Insight:** The system reduced false positives by 40% after incorporating user feedback, demonstrating its adaptive learning capability.

---

## 🚀 Getting Started

### Prerequisites
- n8n instance (self-hosted or cloud)
- Gmail API credentials
- DeepSeek API key
- Google Sheets API credentials

### Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/erfan-Wolf/PhishGuard-Agent.git
   cd PhishGuard-Agent
Import the workflow

Open your n8n instance

Click "Import from File"

Select phishguard_workflow.json

Configure credentials

Set up Gmail API credentials

Add DeepSeek API key

Configure Google Sheets API

Activate the workflow

Enable the workflow in n8n

New emails will be processed automatically

🔍 Sample AI Output
json
{
  "confidence": 0.3,
  "suspicious_elements": [
    "Sender domain mismatch",
    "Urgent payment request",
    "Link to unfamiliar domain"
  ],
  "reasoning": "The sender claims to be from OpenRent but uses an unusual name format. The email urges immediate payment, a common phishing indicator.",
  "safety_suggestion": "Do not click any links. Log in to your OpenRent account directly to verify any payment requests."
}
📈 Future Work
Ensemble AI Models – Combine multiple LLMs (DeepSeek, GPT, Claude) for more robust detection

Expanded Datasets – Include QR code and image-based phishing samples

Federated Learning – Enable privacy-preserving learning across multiple users

Scalable Deployment – Containerise with Docker for enterprise-scale use

📄 License
This project is licensed under the MIT License – see the LICENSE file for details.

🤝 Contributing
Contributions are welcome! If you'd like to improve PhishGuard-Agent, please:

Fork the repository

Create a feature branch

Submit a pull request

📫 Contact
Author: Erfan Mohammadi
GitHub: erfan-Wolf

⭐ Acknowledgements
n8n – Workflow automation platform

DeepSeek – LLM provider

Kaggle – Phishing email datasets

IEEE – Research papers on phishing detection

Note: This project was developed as part of a final-year cybersecurity dissertation at Liverpool John Moores University (LJMU).
