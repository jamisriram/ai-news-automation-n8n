# 🧠 AI News Summarizer with Real-Time Events (n8n + Gemini + SERP API)

An automated AI-powered newsletter system that collects, aggregates, and summarizes the latest AI news, tech updates, and live events — and delivers them directly to your inbox.

---

## 🚀 Overview

This project is a workflow built using **n8n** that generates a daily AI newsletter by combining:

* 📰 AI news from RSS feeds
* 💻 Tech updates from major sources
* 🌍 Real-time AI events using SERP API
* 🤖 AI summarization using Google Gemini
* 📧 Automated email delivery via Gmail

👉 Result: A **personalized AI newsletter in under 2 minutes**

---

## 🧠 Features

* ⏰ Scheduled daily execution (automation)
* 📰 Multi-source data collection (RSS feeds)
* 🌐 Real-time event discovery (SERP API)
* 🔗 Data merging and aggregation
* 🤖 Structured AI summarization
* 📧 Email delivery with formatted content
* 📊 Clean and modular workflow design

---

## 🏗️ Workflow Architecture

```
Schedule Trigger
      ↓
 ┌───────────────┬───────────────┬───────────────┐
 │ AI News Feed  │ Tech Updates  │ Fetch Events  │
 │   (RSS)       │   (RSS)       │  (SERP API)   │
 └───────────────┴───────────────┴───────────────┘
                ↓
          Data Merger
                ↓
        Data Aggregator
                ↓
        AI Summarization (Gemini)
                ↓
           Send Email (Gmail)
```

---

## ⚙️ Tech Stack

* **n8n** – Workflow automation
* **Google Gemini API** – LLM summarization
* **SERP API** – Real-time event search
* **RSS Feeds** – News data sources
* **Gmail API** – Email delivery

---

## 📂 Project Structure

```
.
├── workflow.json        # Exported n8n workflow
├── README.md            # Project documentation
└── screenshots/         # Workflow images
```

---

## 🔑 Setup Instructions

### 1. Clone Repository

```bash
git clone https://github.com/jamisriram/ai-news-automation-n8n.git
cd ai-news-automation-n8n
```

---

### 2. Import Workflow into n8n

* Open n8n
* Click **Import Workflow**
* Upload `workflow.json`

---

### 3. Configure Credentials

#### ✅ Google Gemini API

* Go to Google AI Studio
* Generate API key
* Add in n8n → Credentials → Gemini

#### ✅ SERP API

* Sign up at https://serpapi.com
* Copy API key
* Add in HTTP Request node

#### ✅ Gmail OAuth

* Connect Gmail account in n8n
* Enable email sending permissions

---

### 4. Update API Parameters

In **Fetch Events node**, set:

```
engine = google_events
q = AI Tech Events in India
hl = en
gl = in
api_key = YOUR_SERP_API_KEY
```

---

### 5. Activate Workflow

* Click **Execute Workflow** (test)
* Then enable **Active toggle**

---

## 🧾 Output Format

The system generates a structured newsletter:

```
AI NEWS HIGHLIGHTS
- Top AI developments

TECHNOLOGY UPDATES
- Latest tech news

UPCOMING AI EVENTS
- Events with date, location, links
```

---

## 🧪 Challenges Solved

* Aggregating data from multiple sources
* Handling inconsistent data formats
* Reducing hallucination in LLM outputs
* Combining static (RSS) + dynamic (API) data

---

## 💡 Inspiration

Traditional RSS feeds only provide published content.
This project enhances it by integrating **real-time search across the internet** using SERP API.

---

## 📸 Screenshots

<p align="center">
  <img src="screenshots/Workflow.png" alt="Workflow Screenshot" width="800"/>
</p>

---

## 🏁 Conclusion

This project demonstrates how to build a **production-style AI pipeline** using:

* automation (n8n)
* APIs
* LLMs
* structured prompting

---

## 🤝 Contributing

Feel free to fork this repo and improve the system!

---

## 👨‍💻 Author

Sriram Jami

---
