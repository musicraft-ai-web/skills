# Musicraft API — Webhooks & Error Handling

## Webhook Verification (HMAC-SHA256)

When `webhook_url` is supplied on a `POST` submission, Musicraft sends a `POST` JSON payload upon completion or failure:

- `X-Musicraft-Event`: `job.completed` or `job.failed`
- `X-Musicraft-Job-Id`: Job identifier (`job_...`) — deduplicate webhook deliveries by `(X-Musicraft-Job-Id, X-Musicraft-Event)`
- `X-Musicraft-Delivery-Attempt`: 1-based delivery attempt number (`1`–`5`)
- `X-Musicraft-Signature`: `t=<unix_seconds>,v1=<hex_hmac>` (during 24-hour secret rotation, multiple `v1=` signatures are included; accept if **any** matches).

Delivery behavior: 10-second timeout per attempt, up to 5 attempts with exponential backoff (`30s`, `120s`, `600s`, `1800s`); HTTP `3xx` redirects are not followed.

Signed payload string: `` `${t}.${rawBody}` `` using your account webhook secret (`whsec_...`) from the Developer Console (`/api/console`).

### Node.js Verification

```js
import crypto from "node:crypto";

export function verifyMusicraftWebhook(rawBody, signatureHeader, secret, maxSkewSec = 300) {
  const parts = signatureHeader.split(",").map((kv) => kv.split("="));
  const timestamp = parts.find(([k]) => k === "t")?.[1];
  const signatures = parts.filter(([k]) => k === "v1").map(([, v]) => v);

  if (!timestamp || signatures.length === 0) return false;
  if (Math.abs(Math.floor(Date.now() / 1000) - Number(timestamp)) > maxSkewSec) return false;

  const expected = crypto
    .createHmac("sha256", secret)
    .update(`${timestamp}.${rawBody}`)
    .digest("hex");

  return signatures.some((sig) => {
    if (sig.length !== expected.length) return false;
    return crypto.timingSafeEqual(Buffer.from(sig, "utf8"), Buffer.from(expected, "utf8"));
  });
}
```

### Python Verification

```python
import hashlib
import hmac
import time


def verify_musicraft_webhook(raw_body: bytes, signature_header: str, secret: str, max_skew_sec: int = 300) -> bool:
    parts = [kv.split("=", 1) for kv in signature_header.split(",") if "=" in kv]
    timestamp = next((v for k, v in parts if k == "t"), None)
    signatures = [v for k, v in parts if k == "v1"]

    if not timestamp or not signatures:
        return False
    if abs(int(time.time()) - int(timestamp)) > max_skew_sec:
        return False

    expected = hmac.new(
        secret.encode("utf-8"),
        f"{timestamp}.".encode("utf-8") + raw_body,
        hashlib.sha256,
    ).hexdigest()

    return any(hmac.compare_digest(sig, expected) for sig in signatures)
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

- Always branch on `error.code` and `error.retryable`.
- `stage` is one of `auth`, `validation`, `billing`, `rate_limit`, `input`, `processing`, or `service`. `details` is included when structured validation, billing, scope, or concurrency metadata applies.

## HTTP Status & Retry Policy

| HTTP Status | Typical `error.code` | Retryable | Recommended Agent Action |
|---|---|---|---|
| `400` | `invalid_json` | No | Fix malformed JSON body. |
| `401` | `unauthorized`, `invalid_api_key`, `api_key_revoked` | No | Verify `MUSICRAFT_API_KEY` (`mc_live_...`) is active and not revoked. |
| `402` | `insufficient_balance`, `api_key_monthly_limit_exceeded` | No | Top up API USD wallet at `/api/billing` (covers job reserve, `$0.01` minimum for `POST /v1/uploads`, and any negative outstanding balance) or raise per-key monthly cap in `/api/console`. |
| `403` | `insufficient_scope`, `wallet_suspended`, `account_disabled`, `api_key_disabled` | No | Enable the required scope (`voice-changer`, `sheet-music-scanner`, `audio-to-midi`, or `music-to-sheet`) on the API key, use the same scoped key that created an upload, or check wallet/account status. |
| `404` | `job_not_found`, `upload_not_found` (`DELETE /v1/uploads/{id}`), `file_not_found` | No | Confirm the ID exists, has not expired/been purged, and belongs to the authenticated account. |
| `409` | `idempotency_key_conflict`, `job_not_finished` | No | For `idempotency_key_conflict`, generate a new `Idempotency-Key`; for `job_not_finished` on `DELETE /v1/jobs/{job_id}/files`, wait until the job reaches `completed` or `failed`. |
| `422` | `invalid_request`, `invalid_voice_id`, `invalid_input_media`, `reference_too_short`, `input_too_large`, `input_duration_exceeded`, `input_source_unreachable`, `upload_not_found`, `upload_not_completed`, `source_modified` | `source_modified` only | Fix invalid parameters, unsupported keys, unknown instrument slugs (check `details[].suggestions` and `references/instruments.md`), voice IDs (via `GET /v1/voice-changer/voices`), or unfinished uploads. For `source_modified` (`retryable: true`), wait for the `PUT` upload to finish and retry submission. |
| `429` | `concurrency_limit_exceeded`, `rate_limit_exceeded`, `upload_quota_exceeded` | Yes | Wait `Retry-After` seconds and retry once capacity frees (for `upload_quota_exceeded`, delete unused uploads via `DELETE /v1/uploads/{upload_id}`). |
| `200` (async job) | `no_notes_detected`, `no_sheet_music_detected`, `no_audio_track`, `input_too_short`, `invalid_input_media`, `silent_audio`, `reference_too_short`, `output_too_large`, `processing_timeout`, `processing_failed` | See `retryable` | Asynchronous job failure (`job.status === "failed"`) with automatic 100% refund of reserved funds. For Sheet Music Scanner partial-page failures, the job completes and failed pages are automatically refunded. |
| `502` / `503` | `processing_uncertain` (`502`), `service_unavailable` (`503`) | `503` only | Retry `503` with the same `Idempotency-Key`. On `502 processing_uncertain`, do not blindly resubmit — inspect `error.details.job_id` and poll `GET /v1/jobs/{job_id}` (reservation stays open for callback or 15-minute reconciliation timeout). |
