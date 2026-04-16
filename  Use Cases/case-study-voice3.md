# Case Study: Voice3 — AI-Powered Executive English Training for Portuguese-Speaking Professionals

**Pedro Gomes · Project Manager & Developer · 2026 (In Development)**

---

## TL;DR

Designing and building Voice3, a platform that uses AI to train Portuguese-speaking professionals in business English. The platform simulates real corporate scenarios — meetings, negotiations, presentations — with a Gemini-powered AI coach, realistic ElevenLabs voices, and a structured program that evolves with the learner. Features include a Shadow Coach, Voice DNA profiling, emergency tools, and role-based dashboards for students, coaches, companies, and admins.

---

## The Problem

Portuguese-speaking professionals need business English — but traditional courses don't replicate the pressure of a real boardroom. They teach grammar and vocabulary in isolation, disconnected from the scenarios where professionals actually need to perform: defending scope in meetings, diplomatically refusing a request, handling hostile Q&A sessions, or pitching to international stakeholders.

The gap isn't knowledge — it's practice under realistic conditions, with feedback that goes beyond "correct/incorrect" to address tone, vocabulary sophistication, clarity, and confidence.

## The Solution

Voice3 is a "personal trainer for business English" — an AI-powered platform that combines conversational AI, realistic voice synthesis, and a structured curriculum designed for the Portuguese professional context.

### Core Pillars

**Shadow Coach** — An AI professor powered by Google Gemini that conducts practice sessions. It asks questions, corrects grammar, suggests more executive vocabulary, and adapts to the student's level. Uses ElevenLabs voices (6 available: Rachel, Drew, Sarah, Antoni, Emily, Josh) for natural-sounding conversation. Browser Speech Recognition handles speech-to-text.

**Structured Program** — Thematic chapters like "The Diplomatic Refusal", "Defending Scope in Meetings", and "Capstone & Certification". Each chapter follows a briefing → simulation → debriefing flow.

**Voice DNA** — A linguistic profile that evolves over time, tracking: clarity, vocabulary range, tone, speaking speed, and confidence. This isn't a score — it's a living portrait of the learner's communication style.

**Toolkit** — Emergency tools for real-world situations:
- *Rescue Mode* — "You have a meeting in 10 minutes, here are your key phrases"
- *Grammar Tool* — Quick reference and practice
- *Q&A Gauntlet* — Training for hostile or unexpected questions

**Role-Based Dashboards:**
- Student: personal progress, Voice DNA evolution, session history
- Coach: AI-prepared student reports, progress analytics
- Company: team analytics, ROI visibility
- Admin: full platform management

### Commercial Packs

| Pack | Price | Target |
|---|---|---|
| Starter | €149 | Individual professionals |
| Pro | €349 | Committed learners |
| Advanced | €499 | Power users / executives |
| Enterprise | Custom | Teams and organizations |

## My Role

Project Manager and Developer — responsible for the product vision, architecture decisions, feature prioritization, and full-stack development.

## Tech Stack

| Layer | Technology |
|---|---|
| Frontend | React + TypeScript + Vite, Tailwind CSS, shadcn/ui, Framer Motion, Recharts |
| Backend & Auth | Supabase (PostgreSQL, Edge Functions in Deno, Row Level Security) |
| AI Engine | Edge function `ai-coach` → Lovable API Gateway → Google Gemini 3 Flash Preview |
| Voice (TTS) | ElevenLabs via `elevenlabs-tts` edge function (MP3 audio, 6 voices) |
| Voice (STT) | Browser Speech Recognition API |
| Payments | Stripe (embedded checkout via `create-checkout` edge function) |
| Deploy | Lovable platform, auto-deploy from GitHub (`PedroGGomess/voice3-mastery-hub`) |
| Theming | Custom CSS variables (`--bg-base`, `--gold`, `--text-primary`), serif headings |

## Architecture Highlights

- **Edge Functions (Deno)** handle all server-side logic: AI coaching, text-to-speech proxy, payment processing
- **Row Level Security** enforces access control by role (student, professor, company_admin, admin) at the database level
- **Supabase** provides auth, database, and serverless functions in a single platform — reducing operational complexity
- **Lovable** handles deployment with auto-deploy from the `main` branch on GitHub

## Current Status

In active development. Core architecture defined, AI coaching engine functional, voice integration operational. Building out the full structured program and dashboard views.

## What This Project Demonstrates

Voice3 shows the ability to architect a complex, multi-role SaaS product from scratch — integrating AI (Gemini), voice synthesis (ElevenLabs), real-time audio (Speech Recognition), role-based access control, payment processing (Stripe), and a structured educational program. It's product management and engineering in one: defining what to build, why it matters, and then building it.

---

*Pedro Gomes · pgomes1706@gmail.com · github.com/PedroGGomess/voice3-mastery-hub*
