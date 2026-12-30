# VoiceClone Studio — Frontend

A Next.js web application for zero-shot voice cloning, multilingual script-to-speech generation, reusable voice library management, and credit-based SaaS billing.

> **Repo Scope:** This repository contains the **standalone Next.js frontend** and **technical documentation** prepared for the internship / campus project continuation. The Python ML inference engine, Supabase SQL migrations/Edge Functions, and Modal GPU worker live outside this repository and are documented as integration contracts in [`docs/API_CONTRACT.md`](./docs/API_CONTRACT.md).

---

## Key Features

- **Public Marketing & Interactive Demo** (`/`) — Editorial landing experience with GSAP/Framer Motion choreography, smooth scrolling (Lenis), and an interactive playground with browser-side demo speech synthesis.
- **Authentication Flow** (`/login`, `/signup`, `/forgot-password`, `/reset-password`) — Email/password sign-in, sign-up, password reset, and recovery powered by Supabase Auth.
- **Studio Overview** (`/studio`) — Quick actions, credit balance, recent generations, and active project overview.
- **Voice Lab** (`/studio/voice-lab`) — Upload audio/video files (1–4 reference clips), record directly in the browser (`VoiceRecorder`), trim reference windows (`ReferenceTrimPreview`), optionally save reusable voice profiles, pick synthesis engines, and enforce speaker consent attestation before dispatching jobs.
- **Text-to-Speech Workspace** (`/studio/tts`) — Script editor with presets, word/chunk/duration estimates, timeline cue awareness, voice selector with previews, and engine/expressiveness controls (`exaggeration`, `cfg_weight`).
- **Voice Library** (`/studio/voices`) — Search, filter (`All`, `Favourites`, `Recent`), sort, preview, rename, edit reference transcript, and delete saved voice profiles.
- **Projects Workspace** (`/studio/projects`) — Draft and organize narration scripts locally and jump straight into Text-to-Speech.
- **Generation History** (`/studio/history`) — Date-bucketed generation log with real-time status updates (`queued`, `processing`, `completed`, `failed`), WaveSurfer waveform playback, WAV/MP3 downloads, and batch deletion.
- **Settings & Billing** (`/studio/settings`) — 9 tabs: Profile, Appearance (`light`/`dark`/`system` + reduced motion), Audio Preferences, Billing & Credits (Razorpay Checkout), Usage stats, Notifications, Security, Privacy & JSON metadata export, and Help & Support.
- **Global Studio Shell** — Collapsible sidebar, topbar with live credits/notifications, keyboard command palette (`CommandPalette`), and persistent bottom audio player (`PersistentAudioPlayer`).

---

## Tech Stack

| Layer | Technology |
| --- | --- |
| Framework | Next.js 16 (App Router) |
| UI Library | React 19, TypeScript 5.7 |
| Styling | Tailwind CSS v4 (`@tailwindcss/postcss`) |
| Motion & Scroll | Framer Motion 12, GSAP 3.13, Lenis |
| Audio UI | WaveSurfer.js 7, MediaRecorder API |
| Icons | Lucide React |
| Backend Client | `@supabase/supabase-js` v2 (Auth, Postgres, Storage, Realtime, Edge Functions) |
| Payments | Razorpay Checkout JS |

---

## Quick Start

```bash
# 1. Install dependencies
npm install

# 2. Configure environment variables
cp .env.example .env.local
# Fill in your Supabase project URL and anon key (see docs/SETUP_AND_DEPLOYMENT.md)

# 3. Start the dev server
npm run dev
```

Open [http://localhost:3000](http://localhost:3000).

### Useful Scripts

```bash
npm run dev        # Start Next.js development server
npm run typecheck  # Run TypeScript type checks (tsc --noEmit)
npm run build      # Production build
npm run start      # Run the production build locally
npm run lint       # Run ESLint
```

> **Note:** The marketing landing page (`/`) renders even without Supabase configured. Studio routes (`/studio/*`) require a configured Supabase project (`NEXT_PUBLIC_SUPABASE_URL` and `NEXT_PUBLIC_SUPABASE_ANON_KEY`).

---

## Project Structure

```text
.
├── docs/
│   ├── ARCHITECTURE.md          # System & frontend architecture diagrams
│   ├── FRONTEND_GUIDE.md        # Routes, components, state & styling reference
│   ├── API_CONTRACT.md          # Backend tables, storage, Edge Functions & engines
│   ├── SETUP_AND_DEPLOYMENT.md  # Local setup, env vars, Vercel & Supabase config
│   └── ROADMAP.md               # Known gaps & internship project milestones
├── public/images/               # Landing page visual assets
├── src/
│   ├── app/                     # Next.js App Router pages (landing, auth, studio)
│   ├── components/              # Shared UI, audio widgets & studio shell components
│   └── lib/                     # Supabase client/types, engine metadata & audio helpers
├── .env.example                 # Required public environment variables template
├── next.config.ts               # Next.js configuration (AVIF/WebP image optimization)
├── package.json
└── tsconfig.json
```

---

## Documentation Index

- **[Architecture](./docs/ARCHITECTURE.md)** — How the frontend, Supabase layer, payment gateway, and async GPU worker fit together.
- **[Frontend Guide](./docs/FRONTEND_GUIDE.md)** — Detailed breakdown of routes, components, audio tooling, and client state.
- **[API & Backend Contract](./docs/API_CONTRACT.md)** — Exact database schema, storage buckets, Edge Function payloads, synthesis engines, and script cue syntax.
- **[Setup & Deployment](./docs/SETUP_AND_DEPLOYMENT.md)** — Running locally and deploying to Vercel + Supabase.
- **[Roadmap](./docs/ROADMAP.md)** — Improvements, hardening items, and next steps for the internship camp project.
