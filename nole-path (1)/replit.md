# Nole Path

## Overview
Nole Path — a clickable prototype website for Florida State University Career Center demonstrating 3 AI agent capabilities: Skill Matching, Coaching Chatbot, and Job Scraper. Integrates with AWS Lambda backend endpoints while maintaining fallback to static/client-side data.

## Architecture
- **Frontend**: React + TypeScript with Vite, Shadcn UI components, Tailwind CSS
- **Backend**: Express.js (minimal - serves frontend only, no API routes needed)
- **AWS API**: 5 Lambda endpoints via `client/src/lib/awsApi.ts` at `https://1fdhytb3jl.execute-api.us-east-1.amazonaws.com/prod`
  - `/match` - Job matching (POST, user_id)
  - `/coach` - Career coaching (POST, user_id + question)
  - `/analyze-gap` - Skill gap analysis (POST, user_id)
  - `/tailor-resume` - Resume optimization (POST, student_name + resume_file + job_id)
  - `/aggregate-jobs` - Job aggregation (POST)
- **Data**: Static fallback in `client/src/lib/data.ts`, AWS API for live data
- **Routing**: wouter for client-side routing
- **State**: SessionProvider (React context + sessionStorage) for login, profile, and chat persistence

## Pages
- `/` - Landing page with value prop
- `/login` - Login form + intake questionnaire (prototype, no auth)
- `/dashboard` - Overview with profile summary, top matches, checklist, coach tip
- `/jobs` - Job feed with search/filters and compatibility scores
- `/jobs/:id` - Job detail with compatibility breakdown
- `/coach` - Chat UI with quick action chips, session-persistent messages
- `/interview` - Interview practice with job-context questions, tech/behavioral tabs, feedback
- `/checklist` - Progress tracker with categories
- `/resume` - ATS score analysis and bullet improvements
- `/mentors` - Alumni mentor matching with outreach drafts
- `/walkthrough` - Step-by-step agent process visualization

## Key Features
- Compatibility scoring: base 50, +5 per matched required skill (cap +30), +3 per matched preferred (cap +15), -5 per missing requirement (cap -30), clamped 0-100
- FSU garnet/gold theme via CSS variables
- Dark/light mode toggle
- Login + intake questionnaire with profile summary display on dashboard
- Full persistence across browser sessions (localStorage-backed), clears on logout
- Interview practice with job-specific technical and behavioral questions, hints, example answers, AI feedback
- Logout clears all session state and redirects to /login
- Default demo profile: Maya Rodriguez, CS Junior
- 12 static job listings (8 Web + 4 Nole Network)
- 8 alumni mentors with outreach drafts

## Key Components
- `client/src/components/session-provider.tsx` - SessionProvider context for login state, user profile, chat messages (localStorage-backed)
- `client/src/components/app-sidebar.tsx` - Sidebar navigation with dynamic user name from session
- `client/src/components/theme-provider.tsx` - Light/dark theme toggle

## Running
- `npm run dev` starts Express + Vite dev server on port 5000
