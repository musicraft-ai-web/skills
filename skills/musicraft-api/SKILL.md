---
name: musicraft-api
description: Integrate the MusiCraft Developer API for AI Voice Changer, Sheet Music Scanner, Audio to MIDI, Music to Sheet, and MIDI to Song. Use when converting voices, scanning sheet music PDFs or photos, transcribing audio or video to MIDI or MusicXML, uploading local media, polling jobs, verifying webhooks, or checking API balance.
license: MIT
metadata:
  author: MusiCraft
  version: "1.1"
---

# MusiCraft Developer API

Asynchronous REST API for AI Voice Changer, Sheet Music Scanner, Audio to MIDI, Music to Sheet, and MIDI to Song backed by an isolated pay-as-you-go USD wallet.

## Prerequisites & Authentication

- **Base URL**: `https://api.musicraft.ai` · **Portal**: `https://www.musicraft.ai/api` · **OpenAPI 3.1**: `https://www.musicraft.ai/api/developers/openapi.json`
- **Funding**: Use your existing API wallet balance or [top up from $10](https://www.musicraft.ai/api/billing). Only optional Auto-Reload requires a saved card. Uploads are free when your balance covers the cheapest minimum job allowed by your key for that file type ($0.02 sheet PDF/images with scanner scope; $0.05 audio/video with Audio to MIDI scope, $0.06 Voice Changer, $0.06 Music to Sheet). MIDI to Song requires $0.15 minimum balance; `.mid` files are not accepted by `POST /v1/uploads` (pass a public `https://` `input_midi` URL or a completed `scan_job_id`).
- **Auth Header** (either accepted): `Authorization: Bearer mc_live_...` or `X-API-Key: mc_live_...`
- **Secrets**: Read from `MUSICRAFT_API_KEY` (and `MUSICRAFT_WEBHOOK_SECRET` for webhooks); never hardcode secrets.
- **Idempotency**: Pass `Idempotency-Key: <unique-id>` (`^[A-Za-z0-9_.:-]{1,128}$`) on `POST` job submissions. Persist one unique key per logical job in your job state before sending; reuse it only with the same endpoint and input.

## Workflow & Endpoints

1. Submit via `POST` -> `202 Accepted` (or `200` on terminal replay). Save `id` before polling `Location` (`GET /v1/jobs/{job_id}` on the same API origin) with the same auth header, or pass `webhook_url`.
2. Honor `Retry-After` on submission, pending polls, and `429` throttling; resume polling the saved `id` with backoff after transient network errors.
3. Always inspect `status` even on HTTP `200`. On `completed`, check `output.expired` and `output.missing_files`, then download present signed URLs without forwarding API credentials. On `failed`, inspect `error` and never silently resubmit.
4. Quick smoke test: run `POST /v1/audio-to-midi` with `end_time: 20` ($0.05 for a 20-second clip due to the 60s minimum) before processing full-length audio.

| Capability | Method & Path | Price | Primary Outputs |
|---|---|---|---|
| Voice conversion | `POST /v1/voice-changer` | $0.06 / min | `audio`, `vocal` (when `extract_song_vocal: true`), `output_format`, `duration_seconds` |
| List built-in voices | `GET /v1/voice-changer/voices` | Free (`voice-changer` scope) | `data[]` (`id`, `name`, `category`, `description`, `avatar_url`, `preview_url`, `preview_duration_seconds`) |
| Scan sheet PDF / photos | `POST /v1/sheet-music-scanner` | $0.02 / page | `musicxml`, `midi` (nullable), `audio` (nullable), `duration_seconds`, `tempo_bpm`, `page_count`, `recognized_pages`, `failed_pages` |
| Generate music from MIDI or an existing scan | `POST /v1/midi-to-song` | $0.15 held, $0.075 per delivered track | `tracks[].audio`, `partial` |
| Audio/video to MIDI | `POST /v1/audio-to-midi` | $0.05 / min | `performance_midi`, `quantized_midi`, `preview_synth`, `preview_mix`, `instruments`, `loudness` |
| Audio/video to MusicXML | `POST /v1/music-to-sheet` | $0.06 / min | `musicxml`, `performance_midi`, `quantized_midi`, `preview_synth`, `preview_mix`, `instruments`, `loudness` |
| Pre-signed upload | `POST /v1/uploads` | Free (`201 Created`) | `upload_id`, `upload_url`, `upload_headers` |
| Delete temp upload | `DELETE /v1/uploads/{upload_id}` | Free (idempotent) | `{ upload_id, deleted, purged_at }` |
| Poll job status | `GET /v1/jobs/{job_id}` | Free | Job object (`queued` / `processing` / `completed` / `failed`) |
| Erase job outputs early | `DELETE /v1/jobs/{job_id}/files` | Free (idempotent) | `{ id, deleted_files, purged_at }` |
| List jobs | `GET /v1/jobs` | Free | `{ data: Job[], has_more, next_cursor }` |
| Wallet balance & tier | `GET /v1/account/balance` | Free | Balance, reserved funds, active jobs, concurrency tier, `output_formats` |

- **Pagination & Scopes**: Send `next_cursor` as `cursor` with the same key and filters (`endpoint`, `status`, `limit` 1–100, default 25) until `has_more` is `false`. Job read, list, and file-erasure routes enforce endpoint scopes.
- **Rate Limits**: Per-key limits allow **60 submissions/min** (`POST` jobs and `POST /v1/uploads`) and **120 reads/min** (`GET` and `DELETE`). Honor `Retry-After` on any `429`.

## Request Parameters & Guardrails

All `POST` bodies must be JSON (`Content-Type: application/json`, max 256 KiB jobs, 64 KiB uploads). **Unknown parameters return `422 invalid_request`.** URLs must be public `http://` or `https://` (`https://` for `webhook_url`), max 2048 chars, default ports (`80`/`443`), no credentials, and public hosts (redirect & fetch rules in `references/webhooks-and-errors.md`).

- **Shared audio options** (Voice Changer, Audio to MIDI, Music to Sheet):
  - `source_audio` (required): public URL or `upl_...` upload ID (max 60 min / 3600s, max 1 GiB).
  - Check `output_formats` on `GET /v1/account/balance`. WAV and FLAC outputs require $20 in cumulative valid API top-ups. MP3 remains available and input formats are unchanged.
  - `output_format`: `"mp3"` (default), `"wav"` / `"wav-32"` (Float32), `"wav-16"` (PCM16), or `"flac"`.
  - `start_time` / `end_time` (optional seconds, `end_time - start_time >= 1`, max 3600s): `output.source_audio` is included for clipped audio or video inputs; `output.clip` is included only when `start_time` or `end_time` is supplied.
  - `webhook_url`: optional public `https://` URL.

### 1. Direct File Upload (`POST /v1/uploads`)

- Send `{ "filename": "song.mp3", "size_bytes": 1234567 }` (optional `content_type`). Returns `201 Created`.
- Caps: audio/video (`mp3`, `wav`, `flac`, `m4a`, `mp4`, `mov`, `mkv`, `webm`) max **1 GiB**; PDF (`pdf`) max **50 MiB**; images (`png`, `jpg`, `jpeg`) max **15 MiB**.
- `PUT` raw bytes to `upload_url` within 15 minutes, forwarding `upload_headers` verbatim. **Do not send your API key (`Authorization` or `X-API-Key`) to `upload_url`.** Never send base64 in JSON.
- Wait for `PUT` to finish before submitting; modifying an upload during verification returns retryable `422 source_modified`.
- Scoped keys can upload only file types matching their allowed endpoints and use/delete only their own uploads.
- Uploads expire after **24 hours**; `DELETE /v1/uploads/{upload_id}` is idempotent and blocks new uses immediately. On `429 upload_quota_exceeded`, process existing uploads or wait for `Retry-After` (deletion does not reset this limit).

### 2. AI Voice Changer (`POST /v1/voice-changer`)

- Reference voice (exactly one): `voice_id` (UUID from `GET /v1/voice-changer/voices`, optional `?category=`: `singers`, `anime_cartoon`, `games`, `movies_tv`, `creators`, `narrators`, `memes`) OR `reference_voice` (3–15s URL or `upl_...`; clips > 15s use the first 15s).
- Options: `extract_song_vocal` (default `true`, returns `output.audio` mix + `output.vocal` dry vocal; `false` for speech/dry vocals returns `output.audio`), `pitch_shift` (`"auto"` or `[-12, 12]`, default `"auto"`), `enhance_reference_voice` (default `true`), `add_reverb` (default `true`).

### 3. Sheet Music Scanner (`POST /v1/sheet-music-scanner`)

- Mutually exclusive input: `input_pdf` (single PDF URL or `upl_...`, max 50 MiB; optional 1-based `pages` selector like `"2"`, `"1,3-5"`, `"1,2-4,7"`, max 20 pages, default 1–20) OR `input_images` (1–20 ordered PNG/JPEG URLs or `upl_...`, max 15 MiB each; `pages` rejected with `input_images`). Optional `webhook_url`.
- Only `recognized_pages` are billed ($0.02/page); unused holds release to the wallet.

### 4. Audio to MIDI (`POST /v1/audio-to-midi`) & Music to Sheet (`POST /v1/music-to-sheet`)

- `instruments` (optional `string[]`, 1–16 unique canonical `snake_case` slugs): omit or `null` for auto-detection; read `references/instruments.md` first.
- `instrument_previews` (default `false`): set `true` to return isolated per-instrument URLs under `output.instrument_previews`.
- `lyrics_title` (`/v1/music-to-sheet` only, max 256 chars): `"Artist - Song Title"` for vocal lyrics in MusicXML, `""` for embedded audio tags, or omit/`null` to disable.

### 5. MIDI to Song (`POST /v1/midi-to-song`)

- **Required**: `Idempotency-Key` header (save before sending; reuse only on identical retry), `style`, and exactly one source: `input_midi` (public `https://` `.mid` URL, max 10 MiB; not supported on `POST /v1/uploads`) OR `scan_job_id` (completed Sheet Music Scanner job with no `failed_pages`; key needs both `midi-to-song` and `sheet-music-scanner` scopes).
- **Options**: `bpm` (`"auto"` or 40–240), `instrumental` (defaults to `!lyrics`), `lyrics`, `title`, `audio_influence` (0–1, default 0.75), `style_influence` (0–1, default 0.8), `webhook_url`. Example: `{"input_midi":"https://example.com/piece.mid","style":"Chamber strings","instrumental":true}`.
- **Billing & 480s limit**: Holds $0.15 for two variants (scan charges are separate). Download each `output.tracks[].audio` URL without API credentials. One track completes with `output.partial: true` and $0.075 released; zero fails and releases $0.15. If the reference exceeds 480s (`reference_too_long`), check `error.details.minimum_bpm` and ask the caller before adjusting `bpm` or pages; reuse a valid scan with a fresh `Idempotency-Key` when changing tempo.

## Webhooks

- Payload: `{ event, created_at, data: Job }`. Verify first, then read `data.id` and `data.output` (direct polls use `id` and `output`).
- Verify `X-Musicraft-Signature` (`t=<unix_sec>,v1=<hex_hmac>`) via `HMAC-SHA256(secret, "${t}.${rawBody}")` over raw bytes with constant-time comparison, a 5-minute window, and multi-`v1=` support during 24-hour rotation.
- Acknowledge with `2xx` (no redirects followed) and deduplicate by `(X-Musicraft-Job-Id, X-Musicraft-Event)`. Full retry/resend details and hardened Node.js/Python verifiers are in `references/webhooks-and-errors.md`.

## Billing, Concurrency & Retention

- Top-ups are generally non-refundable in cash; statutory rights apply and unusual charges can be reviewed. See the [refund policy](https://www.musicraft.ai/refund) and [terms](https://www.musicraft.ai/terms).
- **Audio reservations & verification**: Audio jobs reserve the estimated cost when known or the minimum when duration is unknown, and verify input duration asynchronously on all audio jobs before processing starts. Processing runs only if wallet balance and key monthly allowance cover the full selection; audio is never shortened automatically. Unverifiable duration fails with `invalid_input_media`.
- **Settlement & Auto-Reload**: Duration endpoints ($0.06/min Voice Changer, $0.05/min Audio to MIDI, $0.06/min Music to Sheet) bill a 60s minimum, then per second rounded up; Sheet Music Scanner bills $0.02/recognized page. Unused holds release on completion; full holds release on failure. Balances never expire. Optional Auto-Reload charges the saved card when `balance + reserved < threshold` ($2–$500 threshold, $10–$1,000 reload, max 5 per rolling 24h; disable any time in Billing).
- **Concurrency Tiers** (by lifetime valid top-ups; `X-Concurrency-Limit`, `X-Concurrency-Active`, `X-Concurrency-Tier`): < $50 -> **1**, $50+ -> **3**, $250+ -> **5**, $1,000+ -> **10** concurrent jobs.
- **Retention & Erasure**: Signed URLs expire after **3 days** and are purged automatically. Erase early with idempotent `DELETE /v1/jobs/{job_id}/files` once finished (`409 job_not_finished` while in flight). Never auto-resubmit when `output.expired` is `true`.

## Error Handling Summary

- Sync and async failures share `{ error: { code, message, retryable, stage?, details? } }`. Branch on `error.code`, `error.retryable`, and `error.details.retry_action` (`retry_same_request` | `poll_existing` | `new_operation_after_failure`).
- After a lost response or retryable error without a job ID (`429`, `503`, `422 source_modified`, transient `422 input_source_unreachable`, or `retry_action: "retry_same_request"`), honor `Retry-After` and retry with the same `Idempotency-Key` and payload.
- On `502 processing_uncertain` (`retry_action: "poll_existing"`), poll `GET /v1/jobs/{job_id}` using `error.details.job_id`; do not resubmit.
- When `error.details.retry_with_new_key` is `true` (`retry_action: "new_operation_after_failure"`), the failed job is terminal and its hold was released; confirm with the user before starting a new job with a fresh `Idempotency-Key`.
- On `402` or async `insufficient_balance` / `api_key_monthly_limit_exceeded`, read `error.details` (`required_usd`, `available_usd`, `monthly_limit_usd`, `monthly_spent_usd`, `audio_duration_sec`, `max_seconds`, `upload_id`). With user approval, submit a shorter clip (`end_time <= start_time + max_seconds`) using a fresh `Idempotency-Key`.

## Detailed References

- Supported 63 canonical instrument slugs: `references/instruments.md` (online: `https://www.musicraft.ai/api/developers/references/instruments.md`).
- Hardened Node.js & Python webhook verifiers and complete HTTP/async error catalog: `references/webhooks-and-errors.md` (online: `https://www.musicraft.ai/api/developers/references/webhooks-and-errors.md`).
