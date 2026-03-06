# ⚡ Skill Hub — Full Stack Setup Guide

A centralized web platform for managing skill-based learning resources.
**Stack: HTML/CSS/JS · FastAPI · MySQL**

---

## 📁 Project Structure

```
skillhub/
├── database.sql          ← Run this first in MySQL
├── frontend/
│   └── index.html        ← Open in browser (after backend is running)
└── backend/
    ├── main.py           ← FastAPI application
    └── requirements.txt  ← Python dependencies
```

---

## 🚀 Step-by-Step Setup

### STEP 1 — MySQL Database

1. Open MySQL Workbench or terminal:
   ```bash
   mysql -u root -p
   ```

2. Run the setup script:
   ```sql
   SOURCE /path/to/skillhub/database.sql;
   ```
   Or copy-paste the contents of `database.sql` into MySQL Workbench and execute.

3. Verify:
   ```sql
   USE skillhub_db;
   SELECT COUNT(*) FROM skills;   -- Should return 15
   ```

---

### STEP 2 — Backend (FastAPI)

1. Make sure Python 3.8+ is installed:
   ```bash
   python --version
   ```

2. Install dependencies:
   ```bash
   cd skillhub/backend
   pip install -r requirements.txt
   ```

3. **Edit `main.py`** — update your DB credentials:
   ```python
   DB_CONFIG = {
       "host": "localhost",
       "port": 3306,
       "user": "root",           # ← your MySQL username
       "password": "your_pass",  # ← your MySQL password
       "database": "skillhub_db"
   }
   ```

4. Start the backend:
   ```bash
   uvicorn main:app --reload --host 0.0.0.0 --port 8000
   ```

5. Verify at: http://localhost:8000
   - API docs: http://localhost:8000/docs   ← Interactive Swagger UI
   - Health:   http://localhost:8000/health

---

### STEP 3 — Frontend

Simply open `frontend/index.html` in any browser.

> Make sure the backend is running on port 8000 first.
> If you changed the port, update `const API = 'http://localhost:8000'` in index.html.

---

## 🔌 API Endpoints

| Method | Endpoint            | Description              |
|--------|---------------------|--------------------------|
| GET    | /skills             | List all skills (filterable) |
| GET    | /skills/{id}        | Get single skill         |
| POST   | /skills             | Create new skill         |
| PUT    | /skills/{id}        | Update skill             |
| DELETE | /skills/{id}        | Delete skill             |
| GET    | /stats              | Dashboard statistics     |
| GET    | /categories         | List valid categories    |
| GET    | /health             | Health check             |

### Query Parameters for GET /skills:
- `category` — filter by category
- `difficulty` — Beginner / Intermediate / Advanced
- `search` — search title and description
- `limit` / `offset` — pagination

### Example POST /skills body:
```json
{
  "title": "React Hooks Deep Dive",
  "category": "Web Development",
  "description": "Master useState, useEffect, and custom hooks",
  "resource": "https://react.dev/reference/react",
  "difficulty": "Intermediate"
}
```

---

## 🛠️ Testing with Postman

1. Import collection or manually test:
   - GET  `http://localhost:8000/skills`
   - POST `http://localhost:8000/skills` with JSON body
   - PUT  `http://localhost:8000/skills/1` with JSON body
   - DELETE `http://localhost:8000/skills/1`

2. Or use the built-in docs at: http://localhost:8000/docs

---

## 📋 Skill Categories
- Programming
- Web Development
- Data Science
- Cybersecurity
- Cloud Computing
- Soft Skills

## 📊 Difficulty Levels
- Beginner
- Intermediate
- Advanced

---

## ⚠️ Troubleshooting

**"Cannot connect to backend"** in browser:
→ Make sure `uvicorn main:app --reload` is running

**MySQL connection error:**
→ Check DB credentials in `main.py` DB_CONFIG

**CORS error:**
→ The backend already allows all origins. If still failing, check firewall/proxy.

**Port already in use:**
→ Use `--port 8001` and update `const API` in `index.html`
