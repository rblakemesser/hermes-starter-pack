# .env Capability Map

Optional keys in `~/.hermes/.env` and what each unlocks. Missing key = feature silently absent (no error). Check here first when a capability "doesn't exist."

## High value

- `OPENROUTER_API_KEY` — auxiliary models (vision, compression, session search) auto-resolve through this; also a universal model provider. **Get this one if you get only one.**
- `GOOGLE_API_KEY` / `GEMINI_API_KEY` — alternative auxiliary backend; Gemini models.
- `FAL_KEY` — image generation (`image_generate` tool).
- `GROQ_API_KEY` — free-tier Whisper: fast voice-message transcription without local install.

## Nice to have

- `ELEVENLABS_API_KEY` — premium TTS voices (Edge TTS is the free zero-key default).
- `BRAVE_API_KEY` / search-provider keys — better web search, depending on configured engine.
- `GITHUB_TOKEN` — higher GitHub API rate limits (skills hub installs, gh workflows).

## Platform tokens (managed by `hermes gateway setup`)

- `TELEGRAM_BOT_TOKEN`, `TELEGRAM_ALLOWED_USERS`, `TELEGRAM_HOME_CHANNEL`
- `DISCORD_BOT_TOKEN`, Slack tokens, etc. — one set per platform.

## Memory

- `HONCHO_API_KEY` — Honcho cloud memory (Phase 3).

## Rules

- Secrets live in `~/.hermes/.env` only — never in config.yaml, never in chat, never in a git repo.
- After adding a key: `/restart` (gateway) or relaunch the CLI for it to take effect.
