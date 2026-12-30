# Frontend Guide

This document maps every route, component, audio utility, and client-side state key inside `src/`.

---

## Route Map (Next.js App Router)

### Public & SEO Routes

| Route | File | Description |
| --- | --- | --- |
| `/` | `src/app/page.tsx` | Marketing landing page (`LandingExperience`) with interactive demo playground |
| `/opengraph-image` | `src/app/opengraph-image.tsx` | Dynamic Open Graph preview image |
| `/robots.txt` | `src/app/robots.ts` | Crawler directives using `NEXT_PUBLIC_SITE_URL` |
| `/sitemap.xml` | `src/app/sitemap.ts` | Dynamic XML sitemap using `NEXT_PUBLIC_SITE_URL` |

### Authentication Routes

All auth pages reuse `src/components/studio/AuthScreen.tsx` with a different `mode`:

| Route | Mode | Action |
| --- | --- | --- |
| `/login` | `signin` | `supabase.auth.signInWithPassword` |
| `/signup` | `signup` | `supabase.auth.signUp` (email confirmation supported) |
| `/forgot-password` | `forgot` | `supabase.auth.resetPasswordForEmail` |
| `/reset-password` | `reset` | `supabase.auth.updateUser({ password })` |

### Studio Workspace Routes (`/studio/*`)

Wrapped by `src/app/studio/layout.tsx` -> `AppShell` -> `StudioProvider` (sidebar, topbar, command palette, persistent player, auth guard).

| Route | File | Purpose |
| --- | --- | --- |
| `/studio` | `src/app/studio/page.tsx` | Studio overview: quick actions, credit summary, stats, recent jobs |
| `/studio/voice-lab` | `src/app/studio/voice-lab/page.tsx` | Multi-clip upload (1–4 files), mic recording, reference trim preview, save voice profile, engine/prosody controls, consent check & job dispatch |
| `/studio/tts` | `src/app/studio/tts/page.tsx` | Script-to-speech workspace: project title binding, script presets, word/duration estimation, searchable voice picker with audio preview, generation controls |
| `/studio/voices` | `src/app/studio/voices/page.tsx` | Saved voice library: `All` / `Favourites` / `Recent` tabs, search, sort, preview playback, edit drawer (rename / edit transcript), delete confirmation |
| `/studio/projects` | `src/app/studio/projects/page.tsx` | Client-side narration project manager (`localStorage`) with drawer editor and one-click handoff to `/studio/tts` |
| `/studio/history` | `src/app/studio/history/page.tsx` | Date-bucketed (`Today`, `Yesterday`, `This Week`, `Earlier`) generation list with status badges, WaveSurfer playback, downloads, and bulk delete |
| `/studio/settings` | `src/app/studio/settings/page.tsx` | 9 tabs: `profile`, `appearance`, `audio`, `billing`, `usage`, `notifications`, `security`, `privacy` (incl. JSON metadata export), `support` |

---

## Component Catalog

### Shared & Marketing Components (`src/components/`)

| Component | Responsibility |
| --- | --- |
| `BrandMark.tsx` | SVG brand glyph |
| `Navbar.tsx` | Marketing top navigation bar with live credit display when signed in |
| `LandingExperience.tsx` | Full editorial landing page with GSAP scroll triggers and Framer Motion |
| `InteractivePlayground.tsx` | Landing page interactive voice demo using `src/lib/audio/demoSpeech.ts` |
| `PricingModal.tsx` | Razorpay Checkout launcher for `starter`, `creator`, and `pro` credit packs |
| `LegalModal.tsx` | Terms / Privacy / Consent dialog reading `NEXT_PUBLIC_SUPPORT_EMAIL` |
| `VoiceRecorder.tsx` | Browser `MediaRecorder` microphone capture with preview & file output |
| `ReferenceTrimPreview.tsx` | Interactive reference audio/video trim window preview (`start_sec`, `end_sec`) |
| `WaveSurferPlayer.tsx` | Waveform playback widget built on `wavesurfer.js` |

### Studio Shell Components (`src/components/studio/`)

| Component | Responsibility |
| --- | --- |
| `StudioContext.tsx` | Central state provider, Supabase queries, Realtime listener, signed URL cache, local preferences |
| `AppShell.tsx` | Authenticated layout frame connecting sidebar, topbar, command palette, and audio player |
| `AuthScreen.tsx` | Shared sign-in, sign-up, forgot-password, and reset-password UI |
| `Sidebar.tsx` | Collapsible desktop/mobile navigation sidebar |
| `Topbar.tsx` | Credits badge, notifications dropdown, theme toggle, search trigger |
| `CommandPalette.tsx` | Keyboard-friendly quick navigation and action palette |
| `PersistentAudioPlayer.tsx` | Sticky bottom audio player that stays mounted while switching `/studio/*` pages |
| `ConfirmationDialog.tsx` | Reusable destructive-action confirmation modal |
| `EmptyState.tsx` | Standardized empty state panel |
| `FlowingRibbon.tsx` | Decorative SVG waveform accent used in studio page headers |
| `LoadingSkeleton.tsx` | Loading placeholder UI |

---

## Libraries & Utilities (`src/lib/`)

| File | Exports & Purpose |
| --- | --- |
| `src/lib/supabase.ts` | `supabase` client (nullable when env vars are unset), `isSupabaseConfigured`, row types (`UserProfileRow`, `VoiceProfileRow`, `CloneJobRow`, `PaymentOrderRow`), and `extractFunctionError()` helper |
| `src/lib/packs.ts` | `VOICE_ENGINES`, `resolveEffectiveEngine()`, `formatEngineLabel()`, `CREDIT_PACKS`, `SCRIPT_PRESETS`, `countWords()`, `estimateScriptChunks()`, `estimateScriptSeconds()`, `formatSeconds()`, `formatClockTime()` |
| `src/lib/audio/demoSpeech.ts` | Client-side demo audio utility powering the landing page playground |

---

## Client-Side Persistence (`localStorage`)

The studio stores UI preferences and lightweight draft data locally per browser/user:

| Key | Scope | Contents |
| --- | --- | --- |
| `vc_theme` | Global | `"light" \| "dark" \| "system"` |
| `vc_sidebar_collapsed` | Global | Boolean string |
| `vc_reduced_motion` | Global | Boolean string |
| `vc_audio_prefs` | Global | Default language, engine, exaggeration, cfg_weight, voiceId, speed, format, autoplay |
| `vc_notif_prefs` | Global | Notification toggle flags |
| `vc_projects_${uid}` | Per user | Array of `StudioProject` draft scripts |
| `vc_fav_voices_${uid}` | Per user | Array of favourite `voice_profiles.id` strings |
| `vc_read_notifs_${uid}` | Per user | Array of read notification IDs |

> **Campus Project Opportunity:** Moving `projects` and `favourite voices` from `localStorage` into Supabase Postgres tables is a clean first backend milestone (see [`ROADMAP.md`](./ROADMAP.md)).

---

## Important Implementation Notes

- **Graceful unconfigured state:** When `NEXT_PUBLIC_SUPABASE_URL` / `NEXT_PUBLIC_SUPABASE_ANON_KEY` are missing or contain `YOUR_PROJECT_REF`, `isSupabaseConfigured` is `false` and `supabase` is `null` so public routes remain safe to render.
- **Next.js 16 note:** Check `AGENTS.md` before making major Next.js API changes — this repo uses Next.js 16 with React 19 and Tailwind CSS v4.
- **Hardcoded fallback branding:** Several files fall back to `voiceclone-studio.in` / `voiceclone-studio-one.vercel.app` / `support@voiceclone-studio.in` when env vars are unset. Override via `NEXT_PUBLIC_SITE_URL` and `NEXT_PUBLIC_SUPPORT_EMAIL` (and update `AuthScreen.tsx` fallback if rebranding).
