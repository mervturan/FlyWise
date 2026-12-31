
# 🛫 FlyWise — AI-Powered Travel Intelligence

[![GreatUniHack](https://img.shields.io/badge/Hackathon-GreatUniHack%202025-blue)](https://greatunihack2025.devpost.com/)
![Booking.com](https://img.shields.io/badge/Challenge-Booking.com-003580?logo=bookingdotcom&logoColor=white)
![University](https://img.shields.io/badge/University-Manchester-660099)
![Team Project](https://img.shields.io/badge/Project-Team%20Collaboration-64748B)

![Google Gemini](https://img.shields.io/badge/AI-Google%20Gemini-4285F4?logo=googlegemini&logoColor=white)
![Python](https://img.shields.io/badge/Python-3.9+-3776AB?logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/Backend-FastAPI-009688?logo=fastapi&logoColor=white)
![React](https://img.shields.io/badge/Frontend-React-149ECA?logo=react&logoColor=white)
![Vite](https://img.shields.io/badge/Build-Vite-646CFF?logo=vite&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-Express-339933?logo=nodedotjs&logoColor=white)
![Snowflake](https://img.shields.io/badge/Analytics-Snowflake-29B5E8?logo=snowflake&logoColor=white)

![Generative AI](https://img.shields.io/badge/AI-Generative%20AI-8B5CF6)
![Data Analytics](https://img.shields.io/badge/Data-Analytics-FF9800)
![Full Stack](https://img.shields.io/badge/Development-Full%20Stack-007ACC)
![Travel Intelligence](https://img.shields.io/badge/Domain-Travel%20Intelligence-0891B2)

Developed as a collaborative team project during
[GreatUniHack 2025](https://greatunihack2025.devpost.com/)
at The University of Manchester for the **Booking.com challenge**,
FlyWise is an AI-powered travel intelligence platform designed
to help travellers make smarter, data-driven booking decisions.

FlyWise combines flight price analytics, price volatility
analysis and **Google Gemini AI** to help users determine
whether to **book their flights now or wait**, while providing
personalised hotel recommendations based on their budget
and travel preferences.

The application integrates a React frontend, a Python FastAPI
backend and an optional Node.js/Express service with Snowflake
analytics, demonstrating the practical application of
generative AI, data analytics and full-stack software
engineering to real-world travel challenges.

## 🎥 Project Demonstration

Watch our FlyWise screencast to explore the application's
AI-powered travel recommendations, flight price analysis
and interactive user interface.

[![Watch the FlyWise Demo](https://img.youtube.com/vi/yrThH4vW6BI/hqdefault.jpg)](https://youtu.be/yrThH4vW6BI)

▶ [Watch the full project demonstration on YouTube](https://www.youtube.com/watch?v=yrThH4vW6BI)



## 🏆 Hackathon Information

- **Event:** GreatUniHack 2025
- **Challenge:** Booking.com
- **Project:** FlyWise
- **Project Type:** Collaborative Hackathon Project
- **Focus Areas:** Generative AI, Travel Intelligence,
  Data Analytics and Full-Stack Development
- **Official Hackathon Website:**
  [GreatUniHack 2025 – Devpost](https://greatunihack2025.devpost.com/)

---


## ✨ Features

- **Book or Wait Decision Engine** – Analyzes flight price trends and volatility.
- **AI Hotel Finder** – Uses Google Gemini to recommend hotels matching your budget and vibe.
- **FastAPI Backend** – Blazing-fast REST API with clean modular routes.
- **CORS Enabled** – Ready for frontend integration or third-party apps.
- **Optional Node Server** – Adds flight route search and Snowflake analytics.

---

## 🧱 Tech Stack

| Layer                 | Technology                                              |
| --------------------- | ------------------------------------------------------- |
| **Backend Framework** | FastAPI                                                 |
| **Language**          | Python 3.9+                                             |
| **AI Model**          | Google Gemini (`gemini-flash-latest`)                   |
| **Env Config**        | python-dotenv                                           |
| **Server**            | Uvicorn                                                 |
| **Optional**          | Node/Express for flight search, Snowflake for analytics |
| **Frontend**          | React + Vite                                            |

---

## ⚙️ Prerequisites

Before you start, make sure you have:

- 🐍 **Python 3.9+**
- 🧰 **pip** (Python package manager)
- 🔑 **Google Gemini API Key**
- 🟢 **Node.js** (if running the Express service)
- 💾 (Optional) **Snowflake credentials** if using analytics

---

## 🔐 Environment Setup

Create a `.env` file in your root directory:

```env
GEMINI_API_KEY=your_gemini_api_key_here
FLIGHT_API_KEY=your_flight_api_key_here
PORT=the_port_you_want_the_backend_to_be_running_on
```

If you’re enabling Snowflake analytics in the Node service, also add:

```env
SNOWFLAKE_ACCOUNT=...
SNOWFLAKE_USER=...
SNOWFLAKE_PASSWORD=...
SNOWFLAKE_WAREHOUSE=...
SNOWFLAKE_DATABASE=FLYWISE
SNOWFLAKE_SCHEMA=PUBLIC
```

---

## 🚀 Getting the Project Running

Follow these steps to launch **FlyWise** locally.

### 1️⃣ Clone the Repository

```bash
git clone https://github.com/ayaannasim9/FlyWise.git
cd FlyWise
```

---

### 2️⃣ Start the FastAPI Backend (Python)

This is the AI backend that communicates with Google Gemini.

```bash
python -m venv venv
source venv/bin/activate  # on Windows: venv\Scripts\activate
pip install -r requirements.txt

uvicorn main:app --reload --port 7860
```

- Runs at: **http://localhost:7860**
- Make sure your `.env` file contains a valid `GEMINI_API_KEY`.

---

### 3️⃣ Start the Node/Express Flight Routes Server (Optional)

This handles flight search routes and connects to Snowflake for analytics.

```bash
# from the project root
npm install
node index.js
# or
# npm run dev
```

- Runs at: **http://localhost:3000**
- Requires the Snowflake vars if you’re using analytics logging.

---

### 4️⃣ Start the Frontend (Vite + React)

This is the web interface that communicates with both backends.

```bash
cd frontend
npm install
npm run dev
```

- Runs at: **http://localhost:5173**

Make sure your frontend environment file (`frontend/.env` or `.env.local`) points to the backend servers:

```env
VITE_API_BASE=http://localhost:7860
VITE_ROUTES_BASE=http://localhost:3000
```

---

## ✅ What Should Be Running

| Service              | Port | Description                          |
| -------------------- | ---- | ------------------------------------ |
| **FastAPI Backend**  | 7860 | Handles AI and hotel recommendations |
| **Node/Express API** | 3000 | Handles flight routes + analytics    |
| **Frontend (Vite)**  | 5173 | User interface                       |

Keep them all running in separate terminals for full functionality.

---

## 🧩 Example API Endpoints

- `GET /` → Health check for FastAPI server
- `POST /analyze-flight` → Returns “Book” or “Wait” recommendation
- `POST /recommend-hotel` → Returns AI-curated hotel suggestions
- (Node) `GET /flights` → Flight search API

---

## 🤝 Contributing

Pull requests are welcome!  
If you’d like to add features (like a new AI endpoint or analytics dashboard), please open an issue first to discuss your idea.

---
