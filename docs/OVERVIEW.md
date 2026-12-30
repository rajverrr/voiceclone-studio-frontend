# Project Overview

VoiceClone Studio is a web interface where users turn a short voice sample and a text script into downloadable narration audio.

## How It Works

1. **Sign in** with Supabase Auth.
2. **Add a voice sample** in Voice Lab by uploading audio/video or recording in the browser.
3. **Confirm consent**, enter a script, and choose a voice engine (`Auto`, `Chatterbox`, or `Qwen3-TTS`).
4. **Submit generation** — the frontend uploads the reference file to storage and calls the backend job endpoint.
5. **Track & play results** — job status and credit balance update in the UI, and finished WAV/MP3 files play in the waveform player.

## Architecture at a Glance

```mermaid
flowchart LR
  Browser["Next.js Frontend"]
  Supabase["Supabase (Auth, DB, Storage, Realtime)"]
  Worker["GPU Voice Synthesis Service"]
  Payments["Razorpay Checkout"]

  Browser --> Supabase
  Browser --> Payments
  Supabase --> Worker
  Worker --> Supabase
```

## Focus for This Internship Project

- Polish the studio frontend UX and component structure.
- Add reliable demo/mock support so the studio can be previewed cleanly without live keys.
- Improve script editing and side-by-side voice generation comparisons.
- Add automated frontend checks and clean deployment setup.
