# SkillScope — Career & Skill Intelligence Platform

A starter full-stack project combining software development and data analytics.

## Included
- React + Vite + Tailwind-ready frontend structure
- FastAPI backend with REST endpoints
- PostgreSQL schema and sample job-role data
- Resume text skill extraction (starter keyword-based NLP)
- Skill-gap comparison and learning recommendations
- Job-market analytics endpoints and a dashboard page
- Clear separation between frontend, backend, database and analytics

> This is a working starter scaffold, not a finished production platform. Authentication, secure file storage, advanced NLP, live job-posting ingestion and production deployment still need to be implemented and tested.

## Requirements
- Python 3.10+
- Node.js 18+
- PostgreSQL 14+ (optional for the first local demo; API currently uses sample data)

## 1. Start the backend
```bash
cd backend
python -m venv .venv
# Windows PowerShell:
.venv\Scripts\Activate.ps1
# macOS/Linux:
# source .venv/bin/activate
pip install -r requirements.txt
uvicorn app.main:app --reload
```
API docs: http://127.0.0.1:8000/docs

## 2. Start the frontend
Open a second terminal:
```bash
cd frontend
npm install
npm run dev
```
Open the local URL printed by Vite (usually http://localhost:5173).

## 3. PostgreSQL setup (next stage)
Create a database named `skillscope`, then run `database/schema.sql`.
The current demo API uses sample data in `backend/app/data.py` so you can run the app before connecting PostgreSQL.

## Project structure
```text
SkillScope/
├── frontend/                 # React interface
├── backend/                  # FastAPI REST API
│   └── app/
│       ├── analytics/         # Skill extraction and gap analysis
│       └── routers/           # API routes
├── database/                 # PostgreSQL schema and seed SQL
├── docs/                     # Architecture and development roadmap
└── README.md
```

## Current demo workflow
1. Choose a target role.
2. Enter skills you already know, or paste resume text.
3. The backend extracts known skills from the text.
4. SkillScope compares your skills with role requirements.
5. The dashboard displays skill coverage and suggested learning priorities.

## Data transparency
The included job-role requirements are illustrative sample data. They are not live job postings and should not be presented as current market statistics. Replace them with a documented, lawfully collected job-postings dataset before making market-demand claims.

## Roadmap
- [ ] Connect PostgreSQL using SQLAlchemy and environment variables
- [ ] Add secure authentication and role-based access
- [ ] Add PDF/DOCX resume parsing and file validation
- [ ] Improve skill extraction with NLP and a maintained skill taxonomy
- [ ] Import a dated, sourced job-postings dataset
- [ ] Add salary/location analysis where data quality permits
- [ ] Add tests, logging, privacy controls and deployment
