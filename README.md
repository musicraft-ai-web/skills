# Musicraft Agent Skills

Official Agent Skills for integrating and calling the [Musicraft Developer API](https://www.musicraft.ai/api) from AI coding agents and autonomous workflows.

Compatible with **Claude**, **ChatGPT / Codex**, **Gemini**, **Grok**, **DeepSeek**, **Qwen**, **Cursor**, **GitHub Copilot**, and any agent supporting the open `SKILL.md` specification.

## Quick Install

```bash
npx skills add musicraft-ai-web/skills
```

Or install the API skill directly:

```bash
npx skills add musicraft-ai-web/skills --skill musicraft-api
```

### Direct Download

```bash
curl -fsSL https://www.musicraft.ai/api/developers/skill.md \
  -o .agents/skills/musicraft-api/SKILL.md
```

## Available Skills

| Skill | Path | Description |
|---|---|---|
| `musicraft-api` | [`skills/musicraft-api`](skills/musicraft-api/SKILL.md) | Developer API integration for AI Voice Changer (built-in voices or 3–15s reference clips), Sheet Music Scanner (PDF and photo OMR to MusicXML/MIDI), Audio to MIDI (63-instrument polyphonic transcription), and Music to Sheet (audio/video to MusicXML + MIDI), including direct pre-signed uploads, HMAC-SHA256 webhook verification, tiered concurrency, and error handling. |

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

1. Activate your API wallet balance at [Billing & Tiers](https://www.musicraft.ai/api/billing) (claim $1.00 in free trial credit with a $0 non-prepaid card check, or top up from $5). Both processing jobs and local file uploads require an available balance of at least `$0.01`.
2. Create a scoped API key (`mc_live_...`) in the [Musicraft Developer Console](https://www.musicraft.ai/api/console).
3. Export it in your shell or project environment (plus `MUSICRAFT_WEBHOOK_SECRET` if verifying incoming webhooks):

```bash
export MUSICRAFT_API_KEY="mc_live_your_key_here"
# Optional: required only when verifying incoming webhook signatures
export MUSICRAFT_WEBHOOK_SECRET="whsec_your_webhook_secret"
```

## Links

- Website: https://www.musicraft.ai
- Developer Portal: https://www.musicraft.ai/api
- API Reference: https://www.musicraft.ai/api/docs
- OpenAPI 3.1 Spec: https://www.musicraft.ai/api/developers/openapi.json

## License

MIT
