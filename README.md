# Moroccan Smart Carpooling Platform

A full-stack carpooling platform for Morocco with an AI agent that can search, book and manage rides through conversation, in French or Darija.

## Conversational agent

The agent uses Groq function calling: the language model chooses among 35 application tools, which read and act on real data.

```text
User message -> LLM -> tool call -> database -> LLM -> answer
                          |
                          +-> sensitive action? -> ask the user to confirm
```

| Capability | Examples |
|---|---|
| Search and book | find rides, check seats, prepare a booking |
| Drivers | publish, edit or cancel a ride, accept or refuse bookings, revenue summary |
| Account | preferences, alerts, ratings, documents |
| Travel help | distance and duration, tourist information, tracking link |

- **Human in the loop:** actions such as booking, cancelling or publishing wait for confirmation
- **Bounded:** at most 6 tool rounds per message
- **Multilingual extraction:** understands city aliases in French, Arabic, Darija and English

## Platform features

- Email and phone verification, password reset, token refresh
- Rides, bookings, recurring rides and ride alerts
- Messaging, driver and passenger ratings, reports
- Ride tracking and tourist guides
- Administration: users, rides, documents, ratings and reports

## Architecture

```text
Next.js frontend  ->  FastAPI (routes -> services -> models)  ->  PostgreSQL
                                   |
                                   +-> Groq (agent and extraction)
                                   +-> Email and SMS services
```

**Stack:** FastAPI, SQLAlchemy, Alembic, PostgreSQL, Next.js, React, TypeScript

## Installation

```bash
# backend
cd backend
pip install -r requirements.txt
cp .env.example .env        # set DATABASE_URL, JWT secrets, GROQ_API_KEY
alembic upgrade head
uvicorn app.main:app --reload

# frontend (second terminal)
cd frontend
cp .env.local.example .env.local
npm install
npm run dev
```

API documentation: http://localhost:8000/docs

## Project structure

| Path | Content |
|---|---|
| `backend/app/routes/` | API endpoints |
| `backend/app/services/` | Agent, tools, ride search and scoring, email, SMS |
| `backend/app/models/` | Database models |
| `backend/alembic/` | Migrations |
| `frontend/src/` | Web interface |
