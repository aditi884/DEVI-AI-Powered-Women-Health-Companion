# DEVI

**Every She Is a DEVI**

## About

DEVI is an AI-powered women's health and wellness companion. It helps women track their
menstrual cycle, record daily wellness check-ins, understand their own patterns, receive
general Ayurveda-inspired wellness guidance, and talk to an AI companion (also named DEVI)
about how they're feeling.

DEVI is a **wellness product**. It does not diagnose medical conditions and is not a
substitute for professional medical care.

## Features

- Secure registration and login (JWT + bcrypt password hashing)
- Multi-step onboarding covering basic, personal, and health information
- Dashboard with current cycle phase, today's check-in, and a personalized insight
- Cycle tracker with full create/read/update/delete for period records
- Daily check-ins (mood, energy, pain, sleep, water, symptoms) with full CRUD
- A Python microservice that calculates an explainable daily wellness score
- Wellness guidance across food, movement, daily balance, and Ayurveda-inspired ideas
- DEVI AI chatbot, backed by an OpenAI-compatible LLM API, with suggested prompts and
  persisted chat history
- Editable profile page with account deletion

## Tech stack

- **Frontend:** HTML5, CSS3, vanilla JavaScript, the Fetch API
- **Backend:** Node.js, Express.js, PostgreSQL, JWT, bcryptjs, dotenv, CORS
- **Calculation service:** Python 3 + Flask (wellness score)
- **AI:** any OpenAI-compatible chat completion API, called only from the backend

## Project structure

```
DEVI/
├── frontend/     Vanilla HTML/CSS/JS single-page-per-route app
├── backend/      Express API, PostgreSQL access, auth, chat proxy
├── python/       Flask wellness-score microservice
├── database/     schema.sql
├── .env.example
└── package.json
```

## Installation

```bash
git clone <this-repo>
cd DEVI
npm run install:backend
cd python && pip install -r requirements.txt && cd ..
```

## PostgreSQL setup

Create a database and load the schema:

```bash
createdb devi
psql -d devi -f database/schema.sql
```

## Environment variables

Copy `.env.example` to `.env` (in the project root) and fill in your values:

```bash
cp .env.example .env
```

```
PORT=5000

DATABASE_URL=postgresql://postgres:************@localhost:5432/devi

JWT_SECRET=replace-with-a-long-random-string

LLM_API_KEY=YOUR_API_KEY_HERE
LLM_API_URL=https://generativelanguage.googleapis.com/v1beta/openai/chat/completions
LLM_MODEL=gemini-3.6-flash

PYTHON_SERVICE_URL=http://localhost:5001
```

The backend loads this same `.env` file (via `dotenv`), so keep it at the project root.

## Running the Python service

```bash
cd python
python app.py
```

Runs on `http://localhost:5001`.

## Running the backend (serves the frontend too)

```bash
npm start
```

Runs on `http://localhost:5000`. Visit `http://localhost:5000` in your browser — the
Express server serves the `frontend/` folder directly, so there is no separate frontend
process to run.

For auto-restart during development:

```bash
npm run dev
```

## API architecture

```
Browser (vanilla JS, fetch)
      │
      ▼
Express backend  ──►  PostgreSQL (cycles, check-ins, wellness logs, chat history)
      │
      ├──►  Python/Flask  (POST /calculate-wellness)
      │
      └──►  External LLM API  (POST /api/chat proxies to the configured provider)
```

The frontend never talks to PostgreSQL, Python, or the LLM API directly — every request
goes through the Express backend, which is the only place `LLM_API_KEY` and
`DATABASE_URL` exist.

## Security

- Passwords are hashed with bcrypt before storage; plaintext passwords are never saved.
- Authentication uses JWTs signed with `JWT_SECRET`; protected routes verify the token
  via middleware before touching the database.
- All SQL queries use parameterized statements (`$1, $2, ...`) — no string-concatenated
  SQL.
- `LLM_API_KEY` is read only on the server and is never sent to the browser.
- The Express error handler returns a generic message to the client and logs details
  server-side, so raw database errors are never exposed.
- `.env` is excluded via `.gitignore`.

## Medical disclaimer

DEVI is a wellness companion, not a medical device or healthcare provider. It does not
diagnose conditions and should not be used as a substitute for professional medical
advice. If you have concerning symptoms, please consult a qualified healthcare
professional.
