# Full Stack Task SQ

This workspace contains a simple full stack Employee Management application.

## Structure
- `frontend/` - React application built with Vite
- `backend/` - Node.js + Express API server

## Run locally

### Backend
1. `cd backend`
2. `npm install`
3. `cp .env.example .env` and update values
4. `npm run dev`

### Frontend
1. `cd frontend`
2. `npm install`
3. `npm run dev`

## Database
Use MySQL and create the `task_sq` database.

Example SQL:

```sql
CREATE DATABASE task_sq;
USE task_sq;
CREATE TABLE employees (
  id INT AUTO_INCREMENT PRIMARY KEY,
  name VARCHAR(100) NOT NULL,
  email VARCHAR(150) NOT NULL,
  position VARCHAR(100) NOT NULL,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```
"# Api-based-app" 
