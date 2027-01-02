# MusiCraft API — Webhooks & Error Handling

Applies to the MusiCraft Developer API (`https://api.musicraft.ai`). Official Agent Skills repository: [MusiCraft-AI/skills](https://github.com/MusiCraft-AI/skills).

## Webhook Verification (HMAC-SHA256)

When `webhook_url` is supplied on a `POST` job submission, MusiCraft sends a `POST` JSON payload upon completion or failure:

- `X-Musicraft-Event`: `job.completed` or `job.failed`
- `X-Musicraft-Job-Id`: Job identifier (`job_...`) — deduplicate deliveries by `(X-Musicraft-Job-Id, X-Musicraft-Event)`
- `X-Musicraft-Delivery-Attempt`: 1-based delivery attempt number
- `X-Musicraft-Signature`: `t=<unix_seconds>,v1=<hex_hmac>` (during 24-hour secret rotation, multiple `v1=` signatures may be present; accept if **any** matches).

Verify the signature over the raw request bytes before parsing JSON. The payload shape is `{ event, created_at, data: Job }`; read `data.id`, `data.output`, or `data.error`. A completed job may have `data.output.expired: true`, so check for a usable link before downloading.

Acknowledge quickly with any `2xx` status within 10 seconds. Redirects (`3xx`) are not followed and are treated as non-retryable failures. Automatic retries on network errors, `429`, and `5xx` use up to 5 total attempts with backoff delays of `30s`, `120s`, `600s`, and `1800s` (a `Retry-After` header on `429` or `5xx` may extend the delay up to 1 hour). After fixing a failed endpoint, failed deliveries can be manually resent from the Console to the original URL up to 3 times within 3 days of completion while results remain available. Manual resends do not rerun the job or trigger automatic retries.

Signed payload: `"${t}."` concatenated with the exact raw request body bytes, signed with your webhook secret (`whsec_...`) from the Developer Console (`/api/console`).

### Node.js Verification

```js
import crypto from "node:crypto";

export function verifyMusicraftWebhook(rawBody, signatureHeader, secret, maxSkewSec = 300) {
  const isBytes =
    rawBody instanceof Uint8Array ||
    (ArrayBuffer.isView(rawBody) &&
      Object.prototype.toString.call(rawBody) === "[object Uint8Array]");
  if (typeof rawBody !== "string" && !isBytes) return false;
  if (typeof signatureHeader !== "string" || !signatureHeader) return false;
  if (typeof maxSkewSec !== "number" || !Number.isFinite(maxSkewSec) || maxSkewSec < 0) {
    return false;
  }
  const secrets = (Array.isArray(secret) ? secret : [secret]).filter(
    (s) => typeof s === "string" && s.length > 0,
  );
  if (secrets.length === 0) return false;

  const timestamps = [];
  const signatures = [];
  for (const part of signatureHeader.split(",")) {
    const idx = part.indexOf("=");
    if (idx === -1) continue;
    const k = part.slice(0, idx).trim();
    const v = part.slice(idx + 1).trim();
    if (k === "t") timestamps.push(v);
    else if (k === "v1" && /^[0-9a-f]{64}$/i.test(v)) signatures.push(v.toLowerCase());
  }

  if (timestamps.length !== 1 || !/^\d+$/.test(timestamps[0]) || signatures.length === 0) {
    return false;
  }
  const timestamp = timestamps[0];
  const ts = Number(timestamp);
  if (!Number.isSafeInteger(ts) || Math.abs(Math.floor(Date.now() / 1000) - ts) > maxSkewSec) {
    return false;
  }

  return secrets.some((s) => {
    const expected = crypto
      .createHmac("sha256", s)
      .update(`${timestamp}.`)
      .update(rawBody)
      .digest();
    return signatures.some((sig) =>
      crypto.timingSafeEqual(expected, Buffer.from(sig, "hex")),
    );
  });
}
```

### Python Verification

```python
import hashlib
import hmac
import time
from collections.abc import Iterable, Mapping


def verify_musicraft_webhook(
    raw_body: bytes | bytearray,
    signature_header: str,
    secret: str | Iterable[str],
    max_skew_sec: int = 300,
) -> bool:
    if not isinstance(raw_body, (bytes, bytearray)):
        return False
    if not isinstance(signature_header, str) or not signature_header:
        return False
    if (
        isinstance(max_skew_sec, bool)
        or not isinstance(max_skew_sec, (int, float))
        or not (0 <= max_skew_sec < float("inf"))
    ):
        return False
    if isinstance(secret, str):
        raw_secrets = [secret]
    elif isinstance(secret, Iterable) and not isinstance(secret, (bytes, bytearray, Mapping)):
        raw_secrets = list(secret)
    else:
        return False
    secrets = [s for s in raw_secrets if isinstance(s, str) and s]
    if not secrets:
        return False

    timestamps: list[str] = []
    signatures: list[str] = []
    for part in signature_header.split(","):
        if "=" not in part:
            continue
        k, v = (p.strip() for p in part.split("=", 1))
        if k == "t":
            timestamps.append(v)
        elif k == "v1" and len(v) == 64 and all(c in "0123456789abcdefABCDEF" for c in v):
            signatures.append(v.lower())

    if len(timestamps) != 1 or not signatures:
        return False
    timestamp = timestamps[0]
    if not (1 <= len(timestamp) <= 15) or not timestamp.isascii() or not timestamp.isdigit():
        return False
    if abs(int(time.time()) - int(timestamp)) > max_skew_sec:
        return False

    signed_payload = f"{timestamp}.".encode("utf-8") + bytes(raw_body)
    for s in secrets:
        expected = hmac.new(s.encode("utf-8"), signed_payload, hashlib.sha256).hexdigest()
        if any(hmac.compare_digest(expected, sig) for sig in signatures):
            return True
    return False
```

## Unified Error Envelope

Both synchronous HTTP errors and asynchronous job failures (`job.status === "failed"`) return the same structured envelope:

```json
{
  "error": {
    "code": "invalid_input_media",
    "message": "The input file could not be decoded as valid audio, video, PDF, or image.",
    "retryable": false,
    "stage": "input"
  }
}
```

- Always branch on `error.code`, `error.retryable`, and `error.details.retry_action` when present (`retry_same_request` = reuse the same `Idempotency-Key` and payload after `Retry-After`; `poll_existing` = poll `GET /v1/jobs/{job_id}` using `error.details.job_id` without resubmitting; `new_operation_after_failure` = failed job is terminal and hold released, confirm before starting a new job with a fresh `Idempotency-Key`). Persist one unique `Idempotency-Key` per logical job in your job state before submitting.
- `stage` is **optional**; when present, it is one of `auth`, `validation`, `billing`, `rate_limit`, `input`, `processing`, or `service`. `details` is optional and included when structured validation, billing, scope, retry guidance, or concurrency metadata applies.
- If `error.details.retry_with_new_key` is `true` (paired with `error.details.retry_action: "new_operation_after_failure"`), the job failed and its hold was released. Inspect `error.details.job_id` and obtain user confirmation before starting a new job with a fresh `Idempotency-Key`.

## Scopes, Uploads, Deletion & Auto-Reload Notes

- `POST /v1/uploads` returns `201 Created`. Never send `Authorization` or `X-API-Key` headers to `upload_url`.
- `GET /v1/voice-changer/voices` requires the `voice-changer` scope.
- `GET /v1/jobs/{job_id}`, `GET /v1/jobs`, and `DELETE /v1/jobs/{job_id}/files` enforce endpoint scopes (listing returns only jobs for the key's allowed endpoints and returns `403 insufficient_scope` if filtering by a disallowed `endpoint`).
- `DELETE /v1/uploads/{upload_id}` and `DELETE /v1/jobs/{job_id}/files` are idempotent (repeating deletion succeeds with `deleted: false` or `deleted_files: 0`).
- Optional Auto-Reload triggers when `balance + reserved < threshold`.

## HTTP Status & Retry Policy

| HTTP Status | Typical `error.code` | Retryable | Recommended Agent Action |
|---|---|---|---|
| `400` | `invalid_json` | No | Fix malformed JSON body or request size (max 256 KiB for jobs, 64 KiB for uploads). |
| `401` | `unauthorized`, `invalid_api_key`, `api_key_revoked` | No | Verify `MUSICRAFT_API_KEY` (`mc_live_...`) is active and not revoked. |
| `402` | `insufficient_balance`, `api_key_monthly_limit_exceeded` | No | Inspect `error.details` (`required_usd`, `available_usd`, `monthly_limit_usd`, `monthly_spent_usd`, `max_seconds`, and reusable `upload_id` when present). Top up from $10 in `/api/billing` or adjust the key's monthly limit. With user approval, submit a shorter clip (`end_time <= start_time + max_seconds`) or fewer pages using a fresh `Idempotency-Key`. Free uploads require balance covering the cheapest minimum job allowed by the key for that file type; no clip can lower the 60-second audio minimum. |
| `403` | `output_format_locked` | No | No job was created. Request MP3 or unlock WAV and FLAC with $20 in cumulative valid API top-ups. |
| `403` | `insufficient_scope`, `wallet_suspended`, `account_disabled`, `api_key_disabled` | No | Enable the required endpoint scope (`voice-changer`, `sheet-music-scanner`, `audio-to-midi`, `music-to-sheet`, or `midi-to-song`) — including `voice-changer` for `GET /v1/voice-changer/voices` and matching scopes for job reads/listing/erasure and uploads — use the same scoped key that created an upload, or check wallet/account status. |
| `404` | `not_found`, `job_not_found`, `upload_not_found` (`DELETE /v1/uploads/{id}`), `file_not_found` | No | Confirm the route path and that the ID exists, has not expired or been purged, and belongs to the authenticated account. |
| `405` | `method_not_allowed` | No | Use the documented HTTP method for the route (e.g. `POST /v1/uploads`, `GET /v1/jobs`, `DELETE /v1/uploads/{upload_id}`). |
| `409` | `idempotency_key_conflict`, `job_not_finished` | No | For `idempotency_key_conflict`, recover the original request or use a fresh key only for a confirmed new job. For `job_not_finished` on `DELETE /v1/jobs/{job_id}/files`, wait until the job reaches `completed` or `failed`. |
| `410` | `file_link_expired_or_invalid` | No | Signed output download URL is invalid or expired. Re-fetch `GET /v1/jobs/{job_id}` for a fresh signed URL within the 3-day retention window. |
| `416` | _(empty or plain `Content-Range` response)_ | No | Unsatisfiable byte `Range` header on a signed output download URL. Retry without `Range` or within the `Content-Range: bytes */<size>` file length. |
| `422` | `invalid_request`, `invalid_voice_id`, `invalid_audio_url`, `invalid_input_media`, `reference_too_short`, `input_too_large`, `input_duration_exceeded`, `input_source_unreachable`, `upload_not_found`, `upload_not_completed`, `source_modified`, `incomplete_scan`, `scan_unavailable`, `scan_midi_unavailable` | See `retryable` | Distinguish URL validation (`invalid_audio_url`: must be `http://` or `https://`, `<= 2048` chars, default ports `80`/`443`, no credentials, public host across up to 3 redirects), remote fetch failures (`input_source_unreachable`: check `error.details.http_status`; **retryable when `retryable: true`** for transient network errors, timeouts, or remote HTTP `408`/`429`/`5xx`; otherwise supply a direct cookie-free URL or upload the file), schema/parameter errors (`invalid_request`: unknown keys, missing `Idempotency-Key` on `midi-to-song`, invalid clip bounds, unknown instruments with `suggestions`), `midi-to-song` scan preflight checks (`incomplete_scan`: scan has `failed_pages`; `scan_unavailable`: scan not found, expired, or purged; `scan_midi_unavailable`: scan lacks usable MIDI for tempo re-render), and unreadable/oversized/too-short media (`invalid_input_media`, `reference_too_short`, `input_too_large`, `input_duration_exceeded`). For `source_modified` (`retryable: true`), wait for the `PUT` upload to finish and retry submission. |
| `429` | `concurrency_limit_exceeded`, `rate_limit_exceeded`, `upload_quota_exceeded` | See `retryable` | Always honor `Retry-After` when supplied. Per-key limits allow **60 submissions/min** (`POST` jobs and `POST /v1/uploads`) and **120 reads/min** (`GET` and `DELETE`). For `upload_quota_exceeded`, process existing uploads or wait; deleting uploads does not reset this limit. |
| `200` (async job) | `insufficient_balance`, `api_key_monthly_limit_exceeded` | No | All audio jobs verify input duration asynchronously before processing starts; the measured input exceeded the available wallet balance or key monthly allowance, and the full hold was released. Inspect `error.details` (`required_usd`, `available_usd`, `monthly_limit_usd`, `monthly_spent_usd`, `audio_duration_sec`, `max_seconds`, `upload_id`). Only with user approval, submit a shorter range with `end_time` and a fresh `Idempotency-Key`. |
| `200` (async job) | `invalid_request`, `no_notes_detected`, `no_sheet_music_detected`, `no_audio_track`, `input_too_short`, `input_too_large`, `input_duration_exceeded`, `invalid_audio_url`, `input_source_unreachable`, `invalid_input_media`, `input_processing_failed`, `silent_audio`, `reference_too_short`, `reference_too_long`, `incomplete_scan`, `scan_unavailable`, `scan_midi_unavailable`, `midi_too_large`, `source_too_large`, `midi_too_complex`, `invalid_midi`, `silent_reference`, `unsupported_drum`, `reference_unavailable`, `unknown_duration`, `upload_not_found`, `output_too_large`, `job_cancelled`, `processing_timeout`, `processing_failed`, `rate_limit_exceeded`, `service_unavailable`, `account_disabled`, `api_key_disabled`, `api_key_revoked`, `insufficient_scope`, `wallet_suspended` | No (check `retry_with_new_key` / `retry_action`) | The failed job is terminal and releases its entire hold to the API wallet (including `silent_audio` for silent/no-signal audio and `no_notes_detected` when no musical notes are found). All audio jobs verify input media and duration asynchronously before processing starts (unverifiable duration fails with `invalid_input_media`), and account, key, or wallet status changes before processing begins can terminate queued jobs with auth/wallet codes. For `midi-to-song` input errors: `reference_too_long` includes `details.duration_seconds`, `details.max_seconds` (480), and `details.minimum_bpm` when a faster BPM fits within 480s (ask the caller before changing `bpm` or pages); `midi_too_large` / `source_too_large` indicate a MIDI exceeding 10 MiB; `midi_too_complex`, `invalid_midi`, `silent_reference`, and `unsupported_drum` (non-standard percussion pitch) require fixing or simplifying the MIDI; `incomplete_scan`, `scan_unavailable`, `scan_midi_unavailable`, `reference_unavailable`, and `unknown_duration` indicate a missing, changed, or unmeasurable scan/reference. If `error.details.retry_with_new_key` is `true` (`retry_action: "new_operation_after_failure"`), obtain user confirmation before starting a new job with a fresh `Idempotency-Key`. |
| `500` / `502` / `503` | `internal_error` (`500`), `processing_uncertain` (`502`), `service_unavailable` (`502` / `503`), `input_source_unreachable` (`503`) | See `retryable` | For `502 processing_uncertain`, poll `GET /v1/jobs/{job_id}` using `error.details.job_id`. On retryable `500`/`502`/`503` responses without a job ID (including `503 input_source_unreachable` on source verification timeouts), wait for `Retry-After` if supplied and retry with exponential backoff using the original `Idempotency-Key`. |
