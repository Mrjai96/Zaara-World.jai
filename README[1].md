# Zaara World — Company Management System

A full-stack starter website for managing company operations.

## Included
- React + Vite frontend with responsive dashboard and navigation
- Express backend with JWT authentication
- MongoDB storage using Mongoose
- Role-aware API foundation
- Modules: Dashboard, Employees, Departments, Attendance, Leaves, Payroll, Projects, Tasks, Clients, Finance, Meetings, Reports, Settings
- Generic CRUD API for business records

## Requirements
- Node.js 20+
- MongoDB local instance or MongoDB Atlas connection string

## Run locally

### 1. Backend
```bash
cd server
cp .env.example .env
npm install
npm run dev
```
Set `MONGODB_URI` and a long random `JWT_SECRET` in `server/.env`.

### 2. Frontend
Open another terminal:
```bash
cd client
npm install
npm run dev
```
Open the URL shown by Vite (usually http://localhost:5173).

The frontend expects the API at `http://localhost:5000/api`. Set `VITE_API_URL` in `client/.env` if needed.

## Create the first administrator
Register through `POST /api/auth/register` using:
```json
{
  "name": "Zaara World Admin",
  "email": "admin@example.com",
  "password": "ChangeThisPassword123!",
  "role": "admin"
}
```
For a real deployment, disable public admin registration and create administrators manually.

## Important production checklist
- Use HTTPS and a production-grade MongoDB deployment.
- Change all secrets; never commit `.env`.
- Restrict admin registration and implement invitation workflows.
- Add company-specific legal/tax rules before using payroll.
- Configure backups, audit retention, email delivery, file storage and monitoring.
- Review access permissions and privacy requirements before storing employee or salary data.

This is a development starter, not a certified payroll/accounting product.
