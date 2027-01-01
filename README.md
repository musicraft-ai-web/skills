# MusiCraft Agent Skills

Official Agent Skills for integrating and calling the [MusiCraft Developer API](https://www.musicraft.ai/api) from AI coding agents and autonomous workflows.

Compatible with **Claude Code**, **Codex**, **Cursor**, **GitHub Copilot**, **Gemini CLI**, and any agent supporting the open `SKILL.md` specification.

## Quick Install

```bash
npx skills add MusiCraft-AI/skills
```

Or install the API skill directly:

```bash
npx skills add MusiCraft-AI/skills --skill musicraft-api
```

### Direct Download

```bash
curl -fsSL --create-dirs https://www.musicraft.ai/api/developers/skill.md \
  -o .agents/skills/musicraft-api/SKILL.md
curl -fsSL --create-dirs https://www.musicraft.ai/api/developers/references/instruments.md \
  -o .agents/skills/musicraft-api/references/instruments.md
curl -fsSL --create-dirs https://www.musicraft.ai/api/developers/references/webhooks-and-errors.md \
  -o .agents/skills/musicraft-api/references/webhooks-and-errors.md
```

## Available Skills

| Skill | Path | Description |
|---|---|---|
| `musicraft-api` | [`skills/musicraft-api`](skills/musicraft-api/SKILL.md) | Developer API integration for AI Voice Changer, Sheet Music Scanner (PDF and photo OMR to MusicXML/MIDI), Audio to MIDI (63-instrument polyphonic transcription), Music to Sheet (audio/video to MusicXML + MIDI), and MIDI to Song (full-song generation from MIDI or scans), including direct pre-signed uploads, HMAC-SHA256 webhook verification, tiered concurrency, and error handling. |

## Repository Structure

```text
.
├── .claude-plugin/
│   └── marketplace.json
├── skills/
│   └── musicraft-api/
│       ├── SKILL.md
│       └── references/
│           ├── instruments.md
│           └── webhooks-and-errors.md
├── LICENSE
└── README.md
```

## Prerequisites

1. **API Wallet & Billing**: Use your existing API wallet balance or [top up from $10](https://www.musicraft.ai/api/billing) (prepaid USD balance never expires; only optional Auto-Reload requires a saved card). Lossless WAV and FLAC outputs unlock at **$20+** in cumulative valid API top-ups. Audio jobs enforce a 60-second minimum, then bill per second rounded up; scans bill per recognized page; MIDI to Song holds $0.15 ($0.075 per delivered track). Failed jobs release the full hold. See the [refund policy](https://www.musicraft.ai/refund).
2. **Uploads & Retention**: Direct uploads are free when your balance covers the cheapest minimum job allowed by your key for that file type, expire after 24 hours, and can be deleted early via `DELETE /v1/uploads/{upload_id}`. Completed job outputs expire after 3 days and can be erased early via `DELETE /v1/jobs/{job_id}/files`.
3. **API Key**: Create a scoped API key (`mc_live_...`) in the [MusiCraft Developer Console](https://www.musicraft.ai/api/console).
4. **Environment Variables**: Export your key in your shell or project environment (plus `MUSICRAFT_WEBHOOK_SECRET` if verifying incoming webhooks):

```bash
export MUSICRAFT_API_KEY="mc_live_your_key_here"
# Optional: required only when verifying incoming webhook signatures
export MUSICRAFT_WEBHOOK_SECRET="whsec_your_webhook_secret"
```

## Links

- Website: https://www.musicraft.ai
- GitHub Skills Repository: https://github.com/MusiCraft-AI/skills
- Skill Markdown: https://www.musicraft.ai/api/developers/skill.md
- Developer Portal: https://www.musicraft.ai/api
- API Base URL: https://api.musicraft.ai
- API Reference: https://www.musicraft.ai/api/docs
- OpenAPI 3.1 Spec: https://www.musicraft.ai/api/developers/openapi.json

## License

MIT
