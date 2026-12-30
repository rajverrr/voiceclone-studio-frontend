# VoiceClone Studio — Frontend

A Next.js web app for voice cloning, text-to-speech script generation, voice library management, and credit-based usage tracking.

> This repo contains the **frontend** only. Authentication, storage, payments, and voice synthesis connect to an external backend service.

## Features

- **Landing Page (`/`)** — Product overview with an interactive demo playground.
- **Auth (`/login`, `/signup`, `/forgot-password`, `/reset-password`)** — Account sign-in, sign-up, and password reset via Supabase Auth.
- **Studio Overview (`/studio`)** — Quick actions, credit balance, and recent generations.
- **Voice Lab (`/studio/voice-lab`)** — Upload or record reference audio, trim clips, choose a voice engine, confirm speaker consent, and start generation.
- **Text-to-Speech (`/studio/tts`)** — Write or pick script presets, choose a saved voice, and generate audio.
- **Voice Library (`/studio/voices`)** — Search, preview, rename, edit, and delete saved voices.
- **Projects (`/studio/projects`)** — Draft and organize narration scripts.
- **History (`/studio/history`)** — Browse generated tracks, play waveforms, and download WAV/MP3 files.
- **Settings (`/studio/settings`)** — Profile, theme, audio defaults, billing, usage, and privacy controls.

## Tech Stack

- **Framework:** Next.js 16 (App Router), React 19, TypeScript
- **Styling & UI:** Tailwind CSS v4, Lucide React, Framer Motion, GSAP
- **Audio:** WaveSurfer.js, browser MediaRecorder API
- **Services:** Supabase JS (Auth, Database, Storage, Realtime), Razorpay Checkout

## Getting Started

```bash
npm install
cp .env.example .env.local
# Add your Supabase URL and anon key
npm run dev
```

Open [http://localhost:3000](http://localhost:3000).

## Scripts

```bash
npm run dev        # Start dev server
npm run typecheck  # TypeScript check
npm run build      # Production build
npm run start      # Run production build
```

## Docs

- [Overview](./docs/OVERVIEW.md) — High-level app flow and planned direction
- [Frontend Structure](./docs/FRONTEND.md) — Routes, folders, and environment variables
