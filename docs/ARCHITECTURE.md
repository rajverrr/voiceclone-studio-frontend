# Architecture Overview

VoiceClone Studio separates a lightweight, responsive **Next.js frontend** (this repository) from a pay-per-use **backend/GPU pipeline** (Supabase + Modal serverless GPUs + Razorpay). The frontend never handles secret API keys, GPU inference, or payment signature verification.

---

## High-Level System Architecture

```mermaid
flowchart LR
  User["User Browser"]
  Next["Next.js Frontend (this repo)"]
  SupaAuth["Supabase Auth"]
  SupaDB["Supabase Postgres + RLS"]
  SupaRT["Supabase Realtime"]
  SupaStore["Supabase Storage (private)"]
  Edge["Supabase Edge Functions"]
  Razorpay["Razorpay Checkout & API"]
  Modal["Modal GPU Worker (Chatterbox / Qwen3-TTS)"]

  User --> Next
  Next --> SupaAuth
  Next --> SupaDB
  Next --> SupaStore
  SupaRT --> Next
  Next --> Edge
  Edge --> SupaDB
  Edge --> SupaStore
  Edge --> Razorpay
  Next --> Razorpay
  Edge --> Modal
  Modal -->|"Signed upload"| SupaStore
  Modal -->|"HMAC webhook"| Edge
```

### Design Principles

1. **Zero idle compute in the frontend layer:** Long-running voice synthesis runs asynchronously on serverless GPUs; the UI stays responsive and receives updates over Supabase Realtime.
2. **Least-privilege client access:** The browser only holds `NEXT_PUBLIC_SUPABASE_ANON_KEY`. Row-Level Security (RLS) isolates user profiles, voice samples, jobs, and payment orders to `auth.uid()`.
3. **Server-enforced credit accounting:** Credit reservations, refunds, and Razorpay signature verification occur strictly inside Edge Functions / `service_role` Postgres RPCs.
4. **Explicit speaker consent:** Both the UI and the `start-clone-job` Edge Function require `consent_attested: true` before saving a voice profile or running a synthesis job.
5. **Private media with signed URLs:** Reference uploads (`voice-uploads`) and generated outputs (`voice-outputs`) are private buckets. The frontend requests short-lived signed URLs (1 hour for playback/downloads) scoped to `<user_id>/...`.

---

## Asynchronous Voice Cloning Flow

```mermaid
sequenceDiagram
  actor U as User
  participant FE as Next.js Studio
  participant ST as Supabase Storage
  participant FN as start-clone-job
  participant DB as Postgres + Realtime
  participant GPU as Modal GPU Worker
  participant WH as modal-webhook

  U->>FE: Select/record 1-4 clips, write script, attest consent
  FE->>ST: Upload new reference clip(s) to voice-uploads/{uid}/...
  FE->>FN: Invoke start-clone-job (paths, script, language, engine, trim)
  FN->>DB: Estimate duration & atomically reserve credits
  FN->>DB: Insert clone_jobs row (status: queued)
  FN->>ST: Create signed download & upload URLs
  FN->>GPU: Dispatch job payload with x-worker-token
  FN->>DB: Update clone_jobs row (status: processing)
  FN-->>FE: Return { job_id, status: "processing", engine, credits_reserved }
  GPU->>ST: Download reference clip(s), run TTS + mastering, upload WAV/MP3
  GPU->>WH: POST signed webhook (X-Worker-Signature HMAC-SHA256)
  WH->>DB: Settle actual credits, refund unused delta, mark completed/failed
  WH->>ST: Delete temp uploads not tied to a saved voice_profile
  DB-->>FE: Realtime UPDATE on clone_jobs & user_profiles
  FE->>ST: Fetch signed playback URLs for WAV/MP3
  FE-->>U: Render waveform player & update credit balance
```

---

## Credit Top-Up Flow (Razorpay)

1. User selects a pack (`starter`, `creator`, or `pro`) in `PricingModal`.
2. Frontend invokes `create-razorpay-order` with `{ pack_id }`.
3. Server creates the Razorpay order and records a `payment_orders` row with `status = 'created'`.
4. Frontend loads `https://checkout.razorpay.com/v1/checkout.js` and opens the modal.
5. On completion, Razorpay returns `{ razorpay_order_id, razorpay_payment_id, razorpay_signature }`.
6. Frontend invokes `verify-razorpay-payment`, which verifies HMAC-SHA256 on the server and atomically credits `user_profiles.credits_seconds`.
7. Frontend updates displayed credit balance (and Realtime reflects any server updates).

---

## Frontend State & Data Architecture

The studio workspace (`/studio/*`) is wrapped in [`StudioContext.tsx`](../src/components/studio/StudioContext.tsx), which acts as the single client-side coordinator:

- **Authentication & Session:** Listens to Supabase Auth state changes and gates studio access behind `AuthScreen`.
- **Server-Synced Entities:** Hydrates `user_profiles`, `voice_profiles`, `clone_jobs` (latest 50), and `payment_orders` (latest 20).
- **Realtime Channel:** Subscribes to `vc-studio-shell-${uid}` for live changes to `clone_jobs` and `user_profiles`.
- **Signed URL Cache:** Caches 3600s signed URLs for output WAV/MP3 files (`signedAudioUrls`) and reference clips (`refSignedUrls`).
- **Draft & Workspace State:** Shares active script draft (`draftTitle`, `draftScript`, `draftLanguage`, `draftEngine`, `draftExaggeration`, `draftCfgWeight`, `draftVoiceId`) across Studio Overview, Voice Lab, Projects, and Text-to-Speech.
- **Persistent Media Playback:** Drives `PersistentAudioPlayer` across route transitions inside `/studio/*`.
- **Local Browser Preferences:** Persists theme, sidebar state, reduced motion, audio defaults, notification prefs, favourite voices, read notifications, and draft projects in `localStorage`. See [`FRONTEND_GUIDE.md`](./FRONTEND_GUIDE.md) for the exact key list.

---

## Repository Boundaries

| Component | In This Repo? | Purpose |
| --- | --- | --- |
| Next.js 16 App Router frontend | Yes | Marketing site, auth screens, studio workspace, audio UI |
| Static landing assets (`public/images/`) | Yes | Hero and use-case photography |
| Technical documentation (`docs/`) | Yes | Architecture, contracts, setup, roadmap |
| Supabase SQL migrations & Edge Functions | No (contract in `docs/API_CONTRACT.md`) | Schema, RLS, credit ledger, Razorpay & job dispatch |
| Modal GPU worker & Python ML engine | No (contract in `docs/API_CONTRACT.md`) | Chatterbox, Qwen3-TTS, faster-whisper, FFmpeg mastering |
