# Internship Camp Project Roadmap

This repository is the clean frontend starting point for taking **VoiceClone Studio** further during the internship camp project. Below is an honest snapshot of what exists today, known limitations, and prioritized milestones.

---

## What Already Works (Baseline)

- Complete Next.js 16 + React 19 + Tailwind CSS v4 frontend with dark/light/system themes and reduced-motion support.
- Editorial landing page (`/`) with interactive playground demo.
- Full Supabase Auth flows (sign up, sign in, forgot password, reset password).
- Authenticated studio workspace with persistent audio player, command palette, and real-time job/credit updates.
- Voice Lab with multi-clip uploads (1–4 clips), browser mic recording, reference trim preview, dual-engine selector, and consent attestation.
- Voice Library with search/filter/sort, edit drawer, and safe deletion.
- Generation History with date grouping, WaveSurfer playback, WAV/MP3 downloads, and batch cleanup.
- Razorpay Checkout modal integration and 9-tab Settings page.

---

## Known Limitations & Gaps

1. **Client-only projects & favourites:** `projects` (`vc_projects_${uid}`), `favouriteVoiceIds`, and notification read state currently live only in `localStorage` and do not sync across devices.
2. **Hardcoded fallback brand URLs:** If `NEXT_PUBLIC_SITE_URL` / `NEXT_PUBLIC_SUPPORT_EMAIL` are unset, fallback strings still point to `voiceclone-studio.in` and `voiceclone-studio-one.vercel.app`.
3. **No automated frontend tests yet:** Only `tsc --noEmit` and `next build` checks are configured; there are no unit (Vitest/Jest) or E2E (Playwright) tests.
4. **No mock/demo mode for `/studio/*`:** Evaluating studio pages without a live Supabase project shows the unconfigured/auth gate rather than sample data.
5. **Timed script cues lack visual UI support:** The backend supports scene timestamps, pause/hold/resume markers, and pronunciation hints, but `/studio/tts` is currently a plain textarea without syntax highlighting, live validation, or timeline preview.

---

## Suggested Milestones

### Phase 1 — Developer Experience & Clean Foundation
- [ ] Add a clean mock/demo data adapter so reviewers can preview `/studio/*` without needing Supabase keys.
- [ ] Centralize brand config (`name`, `siteUrl`, `supportEmail`) in `src/lib/config.ts` and remove scattered fallback strings.
- [ ] Add Vitest unit tests for `src/lib/packs.ts` (word counting, chunking, timeline duration estimation) and `src/lib/supabase.ts` (`extractFunctionError`).
- [ ] Add GitHub Actions CI (`npm ci`, `npm run typecheck`, `npm run lint`, `npm run build`).

### Phase 2 — Core Studio Upgrades
- [ ] Move **Projects** and **Favourite Voices** from `localStorage` to Supabase Postgres with RLS so they sync across devices.
- [ ] Build a **Script Cue Editor** in `/studio/tts` with live scene timeline parsing, inline warnings for invalid timestamps, and one-click cue insertion (pause, hold/resume, pronunciation).
- [ ] Add **A/B Engine Comparison** view to compare `chatterbox` vs `qwen3_tts` outputs side by side on the same script.
- [ ] Improve upload UX with client-side audio duration check, file format validation, and real upload progress indicators.

### Phase 3 — Production Polish & Reliability
- [ ] Add Playwright E2E smoke tests covering landing page, auth routing, Voice Lab validation, and History filtering.
- [ ] Add keyboard shortcuts help dialog and accessibility audit (ARIA labels, focus traps in modals/drawers, contrast checks).
- [ ] Add Sentry/error-boundary reporting and structured user-facing retry states for failed jobs.
- [ ] Document the new internship camp architecture decisions (ADRs) as the backend evolves.
