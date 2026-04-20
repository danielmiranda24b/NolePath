# NolePath — FSU Internship AI Coach

![Status](https://img.shields.io/badge/Status-Active-brightgreen?style=flat-square)
![React](https://img.shields.io/badge/React-18-61DAFB?style=flat-square&logo=react)
![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6?style=flat-square&logo=typescript)
![Express](https://img.shields.io/badge/Express.js-Node.js-000000?style=flat-square&logo=express)
![Drizzle](https://img.shields.io/badge/Drizzle-ORM-C5F74F?style=flat-square)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-Database-4169E1?style=flat-square&logo=postgresql)

An AI-powered internship coaching platform built for FSU (Florida State University) students. NolePath guides students from resume building to interview prep, with a personalized dashboard, job board, AI coach, and mentor matching — all in one app.

---

## Features

- **AI Interview Coach** — Conversational AI practice for interview questions
- **Job Board** — Browse and view internship opportunities tailored to FSU students
- **Resume Builder** — Build and export a professional resume
- **Mentor Matching** — Connect with mentors based on career goals
- **Onboarding Walkthrough** — Guided setup to get students started quickly
- **Personalized Dashboard** — Track progress across all coaching areas
- **Checklist System** — Step-by-step internship readiness checklist
- **Dark / Light Theme** — Toggle between themes
- **Session-based Auth** — Login and persistent sessions

## Tech Stack

| Layer | Technology |
|-------|-----------|
| Frontend | React 18, TypeScript, Vite, TailwindCSS |
| UI Components | shadcn/ui, Radix UI |
| Routing | Wouter |
| Data Fetching | TanStack Query |
| Backend | Express.js, TypeScript |
| ORM | Drizzle ORM |
| Database | PostgreSQL |
| Runtime | Replit / Node.js |

## How to Run Locally

```bash
git clone https://github.com/danielmiranda24b/NolePath.git
cd NolePath/nole-path\ \(1\)/
npm install
cp .env.example .env   # add your DATABASE_URL
npm run db:push        # initialize database schema
npm run dev            # start dev server
```

App runs at `http://localhost:5000`

## Pages

| Route | Description |
|-------|-------------|
| `/` | Landing page |
| `/login` | Authentication |
| `/dashboard` | Personal progress dashboard |
| `/jobs` | FSU internship job board |
| `/jobs/:id` | Job detail view |
| `/coach` | AI interview coach |
| `/checklist` | Internship readiness checklist |
| `/resume` | Resume builder |
| `/mentors` | Mentor matching |
| `/walkthrough` | Onboarding walkthrough |
| `/interview` | Mock interview practice |

---

Built by [Daniel Miranda](https://danielmiranda24b.github.io)
