# Baseline Config — Rationale

Known-good defaults, learned the hard way. Apply via `hermes config set` (Phase 2 of the runbook).

## Telegram display hygiene

Without these, the bot floods chats with tool-call previews, progress bubbles, and reasoning traces — which non-technical owners read as "the bot is broken / talking to itself."

```yaml
display:
  platforms:
    telegram:
      tool_progress: new        # one progress bubble, updated in place
      tool_preview_length: 80   # short command previews
      cleanup_progress: true    # delete progress bubbles when done
      show_reasoning: false     # never show chain-of-thought in chat
      streaming: false          # send complete messages, not token dribble
```

Note: `agent.verbose: false` does NOT control this — it's backend/debug verbosity. The gateway chat noise is governed by `display.*`.

## Memory

```yaml
memory:
  memory_enabled: true
  user_profile_enabled: true
  provider: honcho   # after Phase 3; otherwise leave default (builtin)
```

## Auxiliary models (the silent-failure trap)

Vision analysis, context compression, and session search run on an "auxiliary" model resolved automatically. If no `OPENROUTER_API_KEY` or `GOOGLE_API_KEY` exists and no explicit auxiliary provider is configured, these features fail **silently** — no error, the capability just doesn't work.

Either ensure one of those keys is present, or pin explicitly:

```bash
hermes config set auxiliary.vision.provider <provider>
hermes config set auxiliary.vision.model <model>
```

## Things to leave alone

- `compression` defaults (threshold 0.50, target 0.20) are fine.
- `agent.max_turns` 90 is fine.
- Don't enable `--yolo` / approval bypass for a new owner. The approval prompt on dangerous commands is a feature; teach them `/approve` and `/deny` on Telegram instead.

## Where things live

| Path | Contents |
|------|----------|
| `~/.hermes/config.yaml` | settings (this file) |
| `~/.hermes/.env` | API keys & secrets |
| `~/.hermes/SOUL.md` | persona (loads fresh each message) |
| `~/.hermes/skills/` | installed skills |
| `~/.hermes/logs/gateway.log` | first place to look when Telegram misbehaves |
