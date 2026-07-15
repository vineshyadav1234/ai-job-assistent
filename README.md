# 🤖 AI Job Hunter Automation

![n8n](https://img.shields.io/badge/n8n-Automation-orange)
!(https://img.shields.io/badge/Groq-AI-blue)
(https://img.shields.io/badge/Apify-LinkedIn-green)
![Google Sheets](https://img.shields.io/badge/Google-Sheets-success)

## 📌 Overview

AI Job Hunter is an end-to-end workflow that automatically searches LinkedIn jobs every morning, evaluates each opportunity using AI, stores the results in Google Sheets, and can notify the user about the best matching jobs.

---

## 🚀 Features

- Automated LinkedIn Job Search
- AI-based Job Match Score
- Missing Skills Detection
- Google Sheets Integration
- Telegram Notifications
- Daily Scheduled Execution
- Duplicate Prevention (optional)

---

## 🏗 Architecture

[Architecture Diagram]

---

## 🔄 Workflow

Schedule Trigger
      ↓
    linkedin
      ↓
Extract Job Details
      ↓
      AI
      ↓
Parse JSON
      ↓
Google Sheets
      ↓
Telegram

---

## 🛠 Tech Stack

- n8n
- Apify
- Groq API
- Google Sheets API
- Telegram Bot API
- JavaScript

---

## 📂 Folder Structure

(Your folder structure)

---

## ⚙ Installation

1. Clone the repository
2. Import the workflow into n8n
3. Configure credentials
4. Add Apify API key
5. Add Groq API key
6. Connect Google Sheets
7. Activate the Schedule Trigger

---

## 📊 Output

| Job | Company | Score | Apply |
|------|----------|-------|--------|

---

## 📈 Future Improvements

- Resume Matching
- Auto Apply
- Cover Letter Generator
- Power BI Dashboard

---

## 👨‍💻 Author

Vinesh Yadav
