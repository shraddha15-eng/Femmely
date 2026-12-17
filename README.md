# Femmely – AI-Powered Women's Health Platform

Femmely is a full-stack web application that brings personalised onboarding, menstrual cycle tracking, a daily wellness tracker, a document-grounded AI health assistant, doctor appointments and video consultation into one secure platform.

> Femmely provides general wellness information only. It does not diagnose, treat or replace professional medical advice. In an emergency, call your local emergency number (112 in India).


## Features

- **Secure authentication:** email and password, followed by a 6-digit email OTP (hashed, 10-minute expiry, limited attempts). Forgot/reset password via OTP.
- **Personalised onboarding:** five quick questions after login (age range, gender, life stage, body concerns, medical history), with an option to keep medical history private from the AI.
- **Cycle tracker:** fixed or variable cycle, predicted next period, estimated ovulation, phases and a monthly calendar (calendar-method estimates, not medical predictions).
- **Smart Wellness Companion and Daily Wellness Tracker:** record water intake (ml), sleep (hours), physical activity (minutes), mood and notes, and review your own progress.
- **AI health assistant (RAG):** FastAPI service using Google Gemini, LangChain embeddings and ChromaDB, with emergency-phrase detection and source citations.
- **Doctor appointments and video consultation:** request, confirm or reject appointments; ZEGOCLOUD video room with server-generated tokens.
- **Settings:** edit profile, change password, download a detailed PDF report, delete account.

## Tech Stack

| Layer | Technology |
|---|---|
| Front end | React, Vite, Tailwind CSS, react-router-dom, axios, lucide-react |
| Back end | Node.js, Express, MongoDB Atlas (Mongoose), JWT, bcryptjs, helmet, cors, express-rate-limit, Nodemailer |
| AI service | Python, FastAPI, Google Gemini (`google-genai`), LangChain, ChromaDB, pypdf |
| Video | ZEGOCLOUD |

## Project Structure

```
femmely/
├── client/        # React + Vite front end (port 5173)
├── server/        # Node.js + Express API (port 5000)
└── ai-service/    # FastAPI RAG service (port 8000)
```

## Getting Started

### Prerequisites
- Node.js 18+ and npm
- Python 3.10+
- MongoDB Atlas connection string
- Google Gemini API key
- Gmail account with an App Password (for OTP emails)
- ZEGOCLOUD App ID and Server Secret (for video calls)

### 1. Clone
```bash
git clone https://github.com/shraddha15-eng/Femmely.git
cd Femmely
```

### 2. Back end
```bash
cd server
npm install
npm run dev
```

### 3. AI service
```bash
cd ai-service
python -m venv venv
venv\Scripts\activate          # Windows (Linux/macOS: source venv/bin/activate)
pip install -r requirements.txt
python create_vectorstore.py   # builds the ChromaDB knowledge base from your PDFs
uvicorn main:app --reload --port 8000
```

### 4. Front end
```bash
cd client
npm install
npm run dev
```
Open http://localhost:5173.

## Environment Variables

Create a `.env` file in each service folder. Never commit real values.

| Service | Variables |
|---|---|
| server | `MONGO_URI`, `JWT_SECRET`, `EMAIL_USER`, `EMAIL_PASS`, `ZEGO_APP_ID`, `ZEGO_SERVER_SECRET` |
| ai-service | `GEMINI_API_KEY` |

## Security Notes

- `.env` files are excluded from Git.
- Secrets such as the Gemini key and the ZEGOCLOUD server secret stay on the server only.
- If a key is ever committed by mistake, rotate it immediately.

## Limitations

- Tested manually only; there is no automated test suite yet.
- The AI assistant depends on the availability of the Gemini API.
- Cycle estimates use the calendar method and are not medical predictions.
- Set up for local development.

## Authors

Shraddha Pal and team, B.Tech CSIT final-year project.
