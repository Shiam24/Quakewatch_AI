# 🌍 QuakeWatch AI

## 🚨 Real-Time Earthquake Monitoring & Alert System

QuakeWatch AI is an intelligent earthquake monitoring system that provides **real-time earthquake updates**, **interactive visualization**, **AI-powered event summaries**, and **instant alerts**. The application helps users monitor seismic activities across the globe through an attractive dashboard built with Streamlit.

---

## 📌 Features

- 🌍 Live Earthquake Data Monitoring
- 📍 Interactive World Map Visualization
- 📊 Earthquake Statistics Dashboard
- 🤖 AI-Generated Earthquake Summary
- 📧 Email Alert Notifications
- 📄 Automatic PDF Report Generation
- 🔍 Filter Earthquakes by
  - Magnitude
  - Date
  - Location
- 📈 Real-Time Charts & Analytics
- ⚡ Instant Data Refresh
- 💻 Modern & Responsive Streamlit UI

---

## 🖼️ Dashboard Preview

> Add screenshots here

```
assets/dashboard.png
assets/map.png
assets/report.png
```

---

## 🛠️ Technologies Used

| Technology | Purpose |
|------------|---------|
| Python | Backend |
| Streamlit | Web Application |
| Pandas | Data Processing |
| Plotly | Interactive Charts |
| Folium | Interactive Earthquake Map |
| ReportLab | PDF Report Generation |
| OpenAI / Gemini API | AI Summary |
| SMTP | Email Alerts |
| USGS Earthquake API | Live Earthquake Data |

---

## 📂 Project Structure

```
QuakeWatch-AI/
│
├── app.py
├── requirements.txt
├── README.md
│
├── assets/
│   ├── dashboard.png
│   ├── map.png
│   └── logo.png
│
├── reports/
│
├── utils/
│   ├── data_loader.py
│   ├── ai_summary.py
│   ├── email_alert.py
│   ├── pdf_report.py
│   └── filters.py
│
└── data/
```

---

## ⚙️ Installation

### Clone Repository

```bash
git clone https://github.com/YourUsername/QuakeWatch-AI.git
```

### Move into Project

```bash
cd QuakeWatch-AI
```

### Create Virtual Environment

```bash
python -m venv venv
```

### Activate Virtual Environment

Windows

```bash
venv\Scripts\activate
```

Linux / Mac

```bash
source venv/bin/activate
```

### Install Requirements

```bash
pip install -r requirements.txt
```

---

## ▶️ Run Application

```bash
streamlit run app.py
```

The application will open automatically in your browser.

---

## 📊 Data Source

Earthquake data is collected in real time from:

**USGS Earthquake API**

Provides:

- Magnitude
- Location
- Latitude
- Longitude
- Depth
- Time
- Earthquake Type

---

## 🤖 AI Summary

The application automatically generates an AI summary including:

- Major earthquakes detected
- Highest magnitude event
- Regions with frequent activity
- Safety recommendations
- Trend analysis

---

## 📧 Email Alerts

Users can receive automatic email alerts when earthquakes exceed a predefined magnitude threshold.

Example:

```
Magnitude : 6.4

Location : Indonesia

Depth : 18 km

Time : 2026-07-03 11:24 UTC
```

---

## 📄 PDF Report

Generate professional earthquake reports including:

- Event Details
- Charts
- Maps
- AI Summary
- Statistics

---

## 📈 Dashboard Features

✔ KPI Cards

✔ Interactive Map

✔ Magnitude Distribution

✔ Top Affected Countries

✔ Recent Earthquake Table

✔ AI Insights

✔ Download Report

✔ Email Alert

---

## 🔮 Future Improvements

- SMS Alerts
- WhatsApp Notifications
- Earthquake Prediction using Machine Learning
- Mobile Application
- Historical Data Analysis
- Multi-language Support

---

## 💡 Use Cases

- Disaster Management
- Government Agencies
- Researchers
- Students
- Public Safety Monitoring
- Emergency Response Teams

---

## 👨‍💻 Author

**Shiam Alex S**

B.Tech – Artificial Intelligence & Data Science

Python Developer | Data Analyst | AI Enthusiast

GitHub:
https://github.com/Shiam24

LinkedIn:
(Add your LinkedIn Profile)

---

## ⭐ Support

If you found this project useful,

⭐ Star the repository

🍴 Fork the project

📢 Share it with others

---

## 📜 License

This project is licensed under the MIT License.
