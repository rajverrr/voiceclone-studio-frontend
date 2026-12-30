# Frontend Structure

## Key Routes

| Route | Purpose |
| --- | --- |
| `/` | Landing page and interactive demo |
| `/login`, `/signup`, `/forgot-password`, `/reset-password` | Authentication screens |
| `/studio` | Studio dashboard overview |
| `/studio/voice-lab` | Reference upload/recording, trim preview, and voice cloning |
| `/studio/tts` | Script-to-speech editor and voice picker |
| `/studio/voices` | Saved voice library |
| `/studio/projects` | Draft script projects |
| `/studio/history` | Generated audio history and downloads |
| `/studio/settings` | Account, appearance, audio defaults, billing, and privacy |

## Source Folders

```text
src/
├── app/                 # App Router pages (public, auth, studio)
├── components/          # Shared UI, landing sections, audio players & modals
│   └── studio/          # Studio layout shell, context provider, sidebar, topbar
└── lib/                 # Supabase client, engine/pack helpers, demo speech
```

## Key Components

- `StudioContext.tsx` — Shared state for auth session, credits, voices, jobs, drafts, and audio playback.
- `AppShell.tsx` — Main `/studio/*` layout with sidebar, topbar, command palette, and persistent bottom audio player.
- `VoiceRecorder.tsx` — Microphone recording in the browser.
- `ReferenceTrimPreview.tsx` — Trim preview for uploaded reference clips.
- `WaveSurferPlayer.tsx` — Waveform audio playback.
- `PricingModal.tsx` — Credit pack checkout UI.

## Environment Variables

Set these in `.env.local` (see `.env.example`):

- `NEXT_PUBLIC_SUPABASE_URL` — Supabase project URL
- `NEXT_PUBLIC_SUPABASE_ANON_KEY` — Supabase public anon key
- `NEXT_PUBLIC_SITE_URL` — App URL for metadata and auth redirects
- `NEXT_PUBLIC_SUPPORT_EMAIL` — Contact email shown in settings and legal modals
