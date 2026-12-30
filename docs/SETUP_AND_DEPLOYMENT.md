# Setup & Deployment Guide

This guide covers running the frontend locally, configuring environment variables, deploying to Vercel, and wiring up the backend services.

---

## 1. Local Development Setup

### Prerequisites
- **Node.js 20+** (recommended LTS)
- **npm 10+**
- *(Optional for full studio features)* A Supabase project matching [`docs/API_CONTRACT.md`](./API_CONTRACT.md)

### Install & Run

```bash
npm install
cp .env.example .env.local
npm run dev
```

Visit [http://localhost:3000](http://localhost:3000).

### Verification Commands

```bash
npm run typecheck   # TypeScript strict check
npm run lint        # ESLint
npm run build       # Production Next.js build
```

---

## 2. Environment Variables

Create `.env.local` from `.env.example` (never commit `.env.local`):

| Variable | Required | Example | Used In |
| --- | --- | --- | --- |
| `NEXT_PUBLIC_SUPABASE_URL` | Yes (for `/studio/*`) | `https://YOUR_PROJECT_REF.supabase.co` | `src/lib/supabase.ts` |
| `NEXT_PUBLIC_SUPABASE_ANON_KEY` | Yes (for `/studio/*`) | `eyJ...` (anon/public key only) | `src/lib/supabase.ts` |
| `NEXT_PUBLIC_SITE_URL` | Recommended | `https://your-domain.com` | `layout.tsx`, `robots.ts`, `sitemap.ts`, `AuthScreen.tsx` |
| `NEXT_PUBLIC_SUPPORT_EMAIL` | Optional | `support@your-domain.com` | `LegalModal.tsx`, `studio/settings/page.tsx` |

> **Security:** Only `NEXT_PUBLIC_*` values belong in the frontend environment. Never expose `SUPABASE_SERVICE_ROLE_KEY`, `RAZORPAY_KEY_SECRET`, `WORKER_AUTH_TOKEN`, or `WORKER_WEBHOOK_SECRET` in client code.

---

## 3. Deploying to Vercel

1. Push this repository to GitHub/GitLab/Bitbucket.
2. Import the repository in [Vercel](https://vercel.com).
3. Configure project settings:
   - **Root Directory:** `./` (the Next.js app lives at repo root)
   - **Framework Preset:** `Next.js`
   - **Build Command:** `npm run build`
4. Add the four `NEXT_PUBLIC_*` environment variables under **Settings → Environment Variables**.
5. Deploy and copy your live URL (e.g., `https://your-app.vercel.app`).

---

## 4. Supabase Configuration Checklist

When pairing this frontend with a Supabase project:

1. **Database schema & RLS:** Create `user_profiles`, `voice_profiles`, `clone_jobs`, and `payment_orders` tables plus the credit RPCs described in [`API_CONTRACT.md`](./API_CONTRACT.md).
2. **Storage buckets:** Create private `voice-uploads` and `voice-outputs` buckets with `<uid>/...` policies.
3. **Realtime:** Enable `supabase_realtime` publication on `clone_jobs` and `user_profiles`.
4. **Edge Functions:** Deploy `start-clone-job`, `create-razorpay-order`, `verify-razorpay-payment`, and `modal-webhook --no-verify-jwt`.
5. **Auth URLs:** Under **Authentication → URL Configuration**:
   - Set **Site URL** to your deployed domain (or `http://localhost:3000` for dev).
   - Add redirect URLs for:
     - `http://localhost:3000/**`
     - `https://your-domain.com/reset-password`
     - `https://your-domain.com/studio`
6. **Edge Function Secrets (backend side):** Set `RAZORPAY_KEY_ID`, `RAZORPAY_KEY_SECRET`, `MODAL_WORKER_URL`, `WORKER_AUTH_TOKEN`, and `WORKER_WEBHOOK_SECRET` in Supabase Secrets — not in Vercel.
