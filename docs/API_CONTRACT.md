# API & Backend Contract

This frontend expects a Supabase backend (Postgres + RLS + Storage + Realtime + Edge Functions) paired with an async GPU inference worker and Razorpay billing. Even though the backend code is not bundled in this repo, this document captures the **exact contract** the UI relies on.

---

## 1. Database Tables (Supabase Postgres)

All tables use Row-Level Security (RLS) scoped to `auth.uid()`.

### `public.user_profiles`
| Column | Type | Notes |
| --- | --- | --- |
| `id` | `uuid` PK | References `auth.users(id)` |
| `email` | `text` | Optional email |
| `credits_seconds` | `integer` | Non-negative; defaults to `60` (free trial on signup) |
| `created_at` | `timestamptz` | Creation timestamp |

- Client permissions: `SELECT` own row. Updates happen server-side only.
- Published to `supabase_realtime`.

### `public.voice_profiles`
| Column | Type | Notes |
| --- | --- | --- |
| `id` | `uuid` PK | Auto-generated |
| `user_id` | `uuid` | Owner (`auth.uid()`) |
| `name` | `text` | Display name |
| `ref_storage_path` | `text` | Primary path in `voice-uploads` (`{uid}/...`) |
| `additional_ref_paths` | `text[]` | Up to 3 extra reference clips (total max 4) |
| `ref_start_sec` | `double precision` | Optional trim start |
| `ref_end_sec` | `double precision` | Optional trim end |
| `ref_text` | `text` | Optional verbatim reference transcript |
| `consent_attested` | `boolean` | Must be `true` (enforced by RLS) |
| `created_at` | `timestamptz` | Creation timestamp |

- Client permissions: `SELECT`, `INSERT` (requires `consent_attested = true`), `UPDATE`, `DELETE` own rows.

### `public.clone_jobs`
| Column | Type | Notes |
| --- | --- | --- |
| `id` | `uuid` PK | Job ID |
| `user_id` | `uuid` | Owner (`auth.uid()`) |
| `status` | `text` | `'queued' \| 'processing' \| 'completed' \| 'failed'` |
| `script` | `text` | Input narration text (1–15,000 chars) |
| `ref_storage_path` | `text` | Primary upload path |
| `additional_ref_paths` | `text[]` | 0–3 extra upload paths |
| `ref_text` | `text \| null` | Reference transcript (auto-filled or user-provided) |
| `language` | `text` | `'English'`, `'Hindi'`, `'Auto'`, etc. |
| `engine` | `text` | `'chatterbox'` or `'qwen3_tts'` |
| `exaggeration` | `numeric(3,2) \| null` | Clamped server-side to `[0.15, 1.00]` |
| `cfg_weight` | `numeric(3,2) \| null` | Clamped server-side to `[0.20, 0.90]` |
| `credits_reserved` | `integer` | `>= 0` (0 allowed for unlimited-generation owner accounts) |
| `credits_charged` | `integer` | Settled duration on completion (`0` on failure) |
| `output_wav_path` | `text \| null` | Path in `voice-outputs` (`{uid}/{jobId}.wav`) |
| `output_mp3_path` | `text \| null` | Path in `voice-outputs` (`{uid}/{jobId}.mp3`) |
| `duration_sec` | `numeric(8,2) \| null` | Actual rendered duration |
| `consent_attested` | `boolean` | Must be `true` |
| `error_message` | `text \| null` | Failure reason (truncated) |
| `created_at` | `timestamptz` | Creation timestamp |
| `completed_at` | `timestamptz \| null` | Completion timestamp |

- Client permissions: `SELECT` own rows; `DELETE` own rows where `status IN ('completed', 'failed')`.
- Published to `supabase_realtime`.

### `public.payment_orders`
| Column | Type | Notes |
| --- | --- | --- |
| `id` | `uuid` PK | Auto-generated |
| `user_id` | `uuid` | Owner (`auth.uid()`) |
| `razorpay_order_id` | `text` unique | Razorpay order ID |
| `razorpay_payment_id` | `text` unique | Set upon verification |
| `pack_id` | `text` | `'starter' \| 'creator' \| 'pro'` |
| `amount_inr_paise` | `integer` | Order amount in INR paise |
| `credits_seconds` | `integer` | Seconds granted upon payment |
| `status` | `text` | `'created' \| 'paid' \| 'failed'` |
| `created_at` | `timestamptz` | Creation timestamp |
| `paid_at` | `timestamptz \| null` | Payment timestamp |

- Client permissions: `SELECT` own rows.

---

## 2. Private Storage Buckets

Both buckets are **private** with a 100 MB file limit and folder-level RLS scoped to `(storage.foldername(name))[1] = auth.uid()::text`.

| Bucket | Client Policies | Contents |
| --- | --- | --- |
| `voice-uploads` | `SELECT`, `INSERT`, `UPDATE`, `DELETE` own prefix | Reference audio/video clips |
| `voice-outputs` | `SELECT`, `DELETE` own prefix | Generated `.wav` and `.mp3` tracks (uploaded by worker via signed URL) |

---

## 3. Edge Functions Invoked by the Frontend

All three functions require a valid Supabase user JWT (`Authorization: Bearer <token>`). Errors return `{ "error": "<message>" }`.

### `POST /functions/v1/start-clone-job`
Validates inputs, reserves estimated credits, inserts `clone_jobs`, generates signed URLs, and dispatches the GPU worker.

**Request JSON**
```json
{
  "script": "Hello everyone, welcome back to the studio.",
  "ref_storage_path": "<uid>/sample.mp4",
  "ref_storage_paths": ["<uid>/sample.mp4"],
  "ref_text": "Optional verbatim transcript (single reference only)",
  "language": "English",
  "engine": "auto",
  "exaggeration": 0.5,
  "cfg_weight": 0.5,
  "start_sec": 0,
  "end_sec": 12.5,
  "consent_attested": true
}
```

**Validation rules**
- `consent_attested` must be `true`.
- `script` length must be 1–15,000 characters.
- `ref_storage_paths` (or single `ref_storage_path`): 1–4 unique paths strictly under `${user.id}/`.
- Trim window: if `end_sec` is set, `end_sec - (start_sec ?? 0) >= 1.5`.
- `engine`: `'auto' | 'chatterbox' | 'qwen3_tts'`. When `'auto'`, selects `'chatterbox'` only for single-reference English jobs; otherwise `'qwen3_tts'`.

**Response JSON (`200`)**
```json
{
  "job_id": "uuid",
  "status": "processing",
  "engine": "chatterbox",
  "credits_reserved": 18
}
```

Common error codes: `400` validation error, `402` insufficient credits, `502` worker unreachable.

### `POST /functions/v1/create-razorpay-order`
Creates a Razorpay order for one of the configured credit packs.

**Request JSON**
```json
{ "pack_id": "starter" }
```

**Response JSON (`200`)**
```json
{
  "order_id": "order_xxxxx",
  "amount": 24900,
  "currency": "INR",
  "key_id": "rzp_test_xxxxx",
  "pack": { "id": "starter", "amountPaise": 24900, "creditsSeconds": 1500 }
}
```

### `POST /functions/v1/verify-razorpay-payment`
Verifies the Razorpay HMAC-SHA256 signature (`razorpay_order_id|razorpay_payment_id`) and idempotently credits `user_profiles.credits_seconds`.

**Request JSON**
```json
{
  "razorpay_order_id": "order_xxxxx",
  "razorpay_payment_id": "pay_xxxxx",
  "razorpay_signature": "hex_signature"
}
```

**Response JSON (`200`)**
```json
{
  "verified": true,
  "credited": true,
  "credits_seconds": 1560
}
```

### Backend-Only Webhook: `POST /functions/v1/modal-webhook`
Called only by the GPU worker (not the frontend). Verified via `X-Worker-Signature` (HMAC-SHA256 of raw request body using `WORKER_WEBHOOK_SECRET`). Settles actual duration credits, refunds unused reserved seconds (or full refund on failure), marks the job `completed`/`failed`, and deletes one-off temporary uploads not referenced by any `voice_profiles` row.

---

## 4. Supported Engines & Credit Packs

### Synthesis Engines (defined in `src/lib/packs.ts`)
| Engine ID | Label | Best For |
| --- | --- | --- |
| `auto` | Smart Mix (Auto) | Default: chooses Chatterbox for English (single ref) and Qwen3-TTS for Hindi/Hinglish/multilingual or multi-ref |
| `chatterbox` | Chatterbox (MIT) | Expressive English conversational cloning with emotion (`exaggeration`) & pacing (`cfg_weight`) |
| `qwen3_tts` | Qwen3-TTS 1.7B (Apache 2.0) | Hindi, Hinglish, regional accents, and multi-reference ICL voice locking |

### Credit Packs (defined in `src/lib/packs.ts`)
| `pack_id` | Name | Price | Credits |
| --- | --- | --- | --- |
| `starter` | Starter Pack | ₹249 | 1,500s (25 min) |
| `creator` | Creator Pack | ₹699 | 5,400s (90 min) |
| `pro` | Studio Pro Pack | ₹1,499 | 15,000s (250 min) |

---

## 5. Script Estimation & Timed Narration Cues

`estimateScriptSeconds(script)` (mirrored in both `src/lib/packs.ts` and `start-clone-job`):
- If Markdown scene headers with timestamps are present (`### Scene | 0:00 - 0:45`), it uses the highest end timestamp (up to 30 min / 1800s).
- Otherwise, it estimates `max(15, ceil(wordCount / 2.2) + 8)` seconds.

The backend worker also supports structured narration cues (e.g., timed scene blocks, `[pause for 2 seconds]`, hold/resume cues, and pronunciation hints like `Word as "wurd"`). Adding live client-side cue linting/preview in `/studio/tts` is a strong future enhancement.
