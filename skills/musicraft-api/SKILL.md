---
name: musicraft-api
description: Integrate and call the Musicraft Developer API (https://api.musicraft.ai) for AI Voice Changer (singing and speech voice conversion with built-in public voices or 3–15s reference clips), Sheet Music Scanner (PDF and photo OMR to MusicXML, MIDI, and MP3 audio preview), Audio to MIDI (polyphonic multi-instrument audio/video to MIDI), and Music to Sheet (audio/video to MusicXML sheet music and MIDI). Use whenever a user asks to convert vocals/songs/speech via API, list Musicraft public voices, scan sheet music PDFs or photos, transcribe audio or video into MIDI or MusicXML sheet music, write Musicraft API client code, upload local media via /v1/uploads, verify Musicraft webhooks, handle job polling or errors, or check API wallet balance and concurrency limits.
---

# Musicraft Developer API

Asynchronous AI Voice Changer, Sheet Music Scanner, Audio to MIDI, and Music to Sheet REST API backed by an isolated pay-as-you-go USD balance.

## Prerequisites & Authentication

- **Base URL**: `https://api.musicraft.ai`
- **Developer Portal**: `https://www.musicraft.ai/api`
- **OpenAPI 3.1 Spec**: `https://www.musicraft.ai/api/developers/openapi.json`
- **API Balance Required**: Activate your API wallet at `https://www.musicraft.ai/api/billing` ($1.00 free trial credit on $0 non-prepaid card check, or top up from $5). Both job submissions and `POST /v1/uploads` require an available balance of at least `$0.01`.
- **Auth Header** (either accepted):
  - `Authorization: Bearer mc_live_...`
  - `X-API-Key: mc_live_...`
- **Env Vars**: Read from `MUSICRAFT_API_KEY` (and `MUSICRAFT_WEBHOOK_SECRET` if verifying webhooks); never hardcode secrets in source code.
- **Idempotency**: Pass `Idempotency-Key: <unique-id>` (`^[A-Za-z0-9_.:-]{1,128}$`) on `POST` job submissions so retries never duplicate jobs or double-charge.

## Endpoint Decision Matrix

All submission endpoints return `202 Accepted` with a job object containing `id` (`"job_..."`). Poll `GET /v1/jobs/{job_id}` or supply `webhook_url`.

| Capability | Method & Path | Price | Primary Outputs |
|---|---|---|---|
| Convert singing or speech voice | `POST /v1/voice-changer` | $0.03 / min | `audio` (mix or vocal), `vocal` (dry vocal when `extract_song_vocal: true`), `output_format`, `duration_seconds` |
| List built-in public voices | `GET /v1/voice-changer/voices` | Free | `data[]` (`id`, `name`, `category`, `description`, `preview_url`) |
| Scan sheet music PDF or photos | `POST /v1/sheet-music-scanner` | $0.01 / page | `musicxml`, `midi`, `audio`, `duration_seconds`, `tempo_bpm`, `page_count`, `recognized_pages`, `failed_pages` |
| Transcribe audio/video to multi-track MIDI | `POST /v1/audio-to-midi` | $0.03 / min | `performance_midi`, `quantized_midi`, `preview_synth`, `preview_mix`, `instruments`, `loudness` (plus `instrument_previews` when enabled) |
| Transcribe audio/video to MusicXML sheet music + MIDI | `POST /v1/music-to-sheet` | $0.04 / min | `musicxml`, `performance_midi`, `quantized_midi`, `preview_synth`, `preview_mix`, `instruments`, `loudness` (plus `instrument_previews` when enabled) |
| Request pre-signed direct file upload | `POST /v1/uploads` | Free (balance >= $0.01) | `upload_id`, `upload_url`, `upload_headers` |
| Delete temporary uploaded file | `DELETE /v1/uploads/{upload_id}` | Free | `{ upload_id, deleted, purged_at }` |
| Poll job status & signed download URLs | `GET /v1/jobs/{job_id}` | Free | Job object (`queued` / `processing` / `completed` / `failed`) |
| Immediately erase hosted job outputs | `DELETE /v1/jobs/{job_id}/files` | Free | `{ id, deleted_files, purged_at }` |
| List recent jobs | `GET /v1/jobs` | Free | `{ data: Job[] }` |
| Check wallet balance & concurrency tier | `GET /v1/account/balance` | Free | USD balance, reserved funds, active jobs, tier limit |

## Request Parameters & Strict Guardrails

All `POST` endpoints accept JSON (`Content-Type: application/json`, max 256 KiB). **Unknown or unsupported parameters are strictly rejected with `422 invalid_request`.**

### 1. Direct File Upload (`POST /v1/uploads`)

- Send `{ "filename": "song.mp3", "size_bytes": 1234567 }` (optional `content_type`).
- Supported extensions & size caps:
  - Audio / video (`mp3`, `wav`, `flac`, `m4a`, `mp4`, `mov`, `mkv`, `webm`): max **1 GiB**.
  - Sheet music PDF (`pdf`): max **50 MiB**.
  - Sheet music images (`png`, `jpg`, `jpeg`): max **15 MiB**.
- `PUT` raw binary bytes directly to `upload_url`, **forwarding `upload_headers` (`Content-Type` and `Content-Length`) verbatim** within 15 minutes. Never send base64 files in JSON.
- On first job submission, the uploaded file is atomically frozen into an immutable copy before verification and processing. Wait for your `PUT` upload to finish before submitting; overwriting the upload URL while a job is verifying returns retryable `422 source_modified`.
- Scoped API keys (keys restricted to a subset of endpoints) can only submit jobs with or delete uploads created by that same key.
- Max 50 active uploads per account; auto-purged after 24 hours.

### 2. AI Voice Changer (`POST /v1/voice-changer`)

- **`source_audio`** (required): Public `http://` / `https://` URL (max 60 min / 3600s, max 1.5 GiB; private IPs rejected) OR `upl_...` upload ID from `POST /v1/uploads` (max 1 GiB). URL vs upload ID is detected automatically.
- **Reference voice** (provide exactly one):
  - `voice_id`: UUID from `GET /v1/voice-changer/voices` (optional `?category=` filter: `singers`, `anime_cartoon`, `games`, `movies_tv`, `creators`, `narrators`, `memes`; all built-in voices work for both singing and speech).
  - `reference_voice`: Public HTTP(S) URL OR `upl_...` upload ID for a 3–15s reference audio/video clip (clips > 15s use the first 15s).
- **Form-aligned options**:
  - `extract_song_vocal` (boolean, default `true`): Extract song vocals before converting and remix with accompaniment. When `true`, completed outputs return both `output.audio` (final mix) and `output.vocal` (converted dry vocal). Set `false` for dry vocals or speech (returns `output.audio`).
  - `pitch_shift` (`"auto"` or number in `[-12, 12]`, default `"auto"`): Automatic pitch alignment or explicit semitone shift (`0` = no shift).
  - `enhance_reference_voice` (boolean, default `true`): Clean noise and reverb from the reference clip before timbre extraction.
  - `add_reverb` (boolean, default `true`): Add adaptive vocal reverb to the converted mix (when `extract_song_vocal: true`).
  - `output_format` (`"mp3" | "wav" | "wav-16" | "wav-32" | "flac"`, default `"mp3"`): `wav-16` returns 16-bit PCM WAV; `wav` / `wav-32` return 32-bit float WAV.
  - `start_time` / `end_time` (optional numbers in seconds): Clip window (`end_time - start_time >= 1`, max 3600s). When clipping or video input is used, completed outputs also include `output.source_audio` and `output.clip`.
  - `webhook_url` (optional public `https://` URL).

### 3. Sheet Music Scanner (`POST /v1/sheet-music-scanner`)

- **Input mode** (strictly mutually exclusive — provide either `input_pdf` OR `input_images`):
  - **Single PDF (`input_pdf`)**: Public HTTP(S) URL or `upl_...` upload ID of a single PDF (max 50 MiB).
    - Optionally pass `pages` as a 1-based string selector supporting single pages, lists, ranges, and composite combinations (e.g. `"2"`, `"1,2,3"`, `"1,3-5"`, `"1,2-4,7"`; max 20 pages; defaults to pages 1–20).
  - **One or more score images (`input_images`)**: Array of 1–20 ordered PNG/JPEG images (max 15 MiB each). Each item may be a public HTTP(S) URL or a `upl_...` image upload ID. (`pages` is not accepted with `input_images`.)
- `webhook_url` (optional public `https://` URL).
- **Outputs**: `output.musicxml`, `output.midi`, `output.audio` (MP3 preview), `output.duration_seconds`, `output.tempo_bpm`, `output.page_count`, `output.recognized_pages`, `output.failed_pages`, `output.expires_at`.
- **Partial-page billing**: Only `recognized_pages` are charged ($0.01/page); failed pages are automatically refunded on settlement.

### 4. Audio to MIDI (`POST /v1/audio-to-midi`) & Music to Sheet (`POST /v1/music-to-sheet`)

- **`source_audio`** (required): Public `http://` / `https://` URL (max 60 min / 3600s, max 1.5 GiB; private IPs rejected) OR `upl_...` upload ID from `POST /v1/uploads` (max 1 GiB). URL vs upload ID is detected automatically.
- **`instruments`** (optional `string[]`, 1–16 unique slugs): Omit or pass `null` for automatic instrument detection. When provided, use canonical slugs from `references/instruments.md` (63 instruments across 9 families).
- **`instrument_previews`** (optional boolean, default `false`): Set `true` to synthesize and return isolated per-instrument preview URLs under `output.instrument_previews`. Leave `false` when you do not need isolated audio tracks so jobs complete faster.
- **`lyrics_title`** (`/v1/music-to-sheet` only, optional string, max 256 chars): Song title (`"Artist - Song Title"`) for synchronized vocal lyrics alignment in MusicXML. Pass `""` to auto-match from embedded audio metadata tags, or omit/`null` to disable. Never pass `lyrics_title` to `/v1/audio-to-midi`.
- **`output_format`** (`"mp3" | "wav" | "wav-16" | "wav-32" | "flac"`, default `"mp3"`): Encoding for synthesized preview audio (`preview_synth`, `preview_mix`, `instrument_previews`).
- **`start_time` / `end_time`** (optional numbers in seconds): Clip window (`end_time - start_time >= 1`, max 3600s). When clipping or video input is used, completed outputs also include `output.source_audio` and `output.clip`.
- **`webhook_url`** (optional public `https://` URL).
- **Outputs**: `output.performance_midi`, `output.quantized_midi`, `output.preview_synth`, `output.preview_mix`, `output.instruments`, `output.loudness`, `output.duration_seconds`, `output.output_format`, `output.expires_at` (plus `output.musicxml` on `/v1/music-to-sheet`, and `output.instrument_previews` when requested).

## Webhook Verification (HMAC-SHA256)

- **Headers**: `X-Musicraft-Event` (`job.completed` | `job.failed`), `X-Musicraft-Job-Id` (`job_...`), `X-Musicraft-Delivery-Attempt` (`1`–`5`), `X-Musicraft-Signature: t=<unix_sec>,v1=<hex_hmac>`.
- **Signature**: Compute `HMAC-SHA256(secret, "${t}.${rawBody}")` using your Console webhook secret (`whsec_...`) with constant-time comparison. During 24-hour secret rotation, multiple `v1=` signatures may be present; accept if any matches, and verify `t` is within 5 minutes.
- **Delivery**: 10-second timeout per attempt, up to 5 attempts with exponential backoff (`30s`, `120s`, `600s`, `1800s`), no 3xx redirects; deduplicate by `(X-Musicraft-Job-Id, X-Musicraft-Event)`.

## Billing, Concurrency & Retention

- **Free Trial Credit**: New accounts receive **$1.00 in free API trial credit** after a $0 non-prepaid card check at `https://www.musicraft.ai/api/billing` (one claim per card/account/email; excluded from concurrency tier totals).
- **Billing & Auto-Reload**: Duration-billed endpoints — Voice Changer ($0.03/min), Audio to MIDI ($0.03/min), and Music to Sheet ($0.04/min) — all enforce a 20s minimum then bill in 10s increments; Sheet Music Scanner ($0.01/page) bills per recognized page. Funds are reserved upfront and settled against independently verified output duration or recognized pages on completion — unused reserves and failed jobs are refunded automatically. If actual settled usage exceeds the initial hold and drives the wallet negative, new submissions are blocked with `402 insufficient_balance` until topped up. Balances never expire; manual top-ups from $5 or optional threshold Auto-Reload (up to 5/day).
- **Account-Level Concurrency Tiers** (by lifetime valid top-ups; `202` and `429` responses include `X-Concurrency-Limit`, `X-Concurrency-Active`, `X-Concurrency-Tier`):
- < $50 -> **1** concurrent in-flight job
- $50+ -> **3** concurrent in-flight jobs
- $200+ -> **5** concurrent in-flight jobs
- $500+ -> **10** concurrent in-flight jobs
- **Result Hosting & Erasure**: Signed download URLs expire after **3 days** and are purged automatically. To erase files early, call `DELETE /v1/jobs/{job_id}/files` after the job reaches `completed` or `failed` (calling while in flight returns `409 job_not_finished`).

## Error Handling & Retries

- Sync and async failures share `{ error: { code, message, retryable, stage, details } }`. Always branch on `error.code` and `error.retryable`.
- Retry `429 concurrency_limit_exceeded` / `rate_limit_exceeded` after `Retry-After`; retry `503 service_unavailable` with the same `Idempotency-Key`; retry `422 source_modified` once your upload `PUT` completes.
- On `502 processing_uncertain`, do **not** blindly resubmit — inspect `error.details.job_id` and poll `GET /v1/jobs/{job_id}` (the job and reservation remain open for callback reconciliation or automatic refund after 15 minutes).
- Do not retry `400`, `401`, `402`, `403`, `404`, `409`, or non-retryable `422` responses without fixing the input, scope, or wallet issue.

## Detailed References

- Full list of 63 valid canonical instrument slugs for `/v1/audio-to-midi` and `/v1/music-to-sheet`: read `references/instruments.md` before populating `instruments`.
- Full webhook HMAC-SHA256 verification snippets (Node.js & Python) and complete HTTP/async error catalog: read `references/webhooks-and-errors.md`.
