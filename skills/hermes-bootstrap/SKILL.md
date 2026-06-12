---
name: hermes-bootstrap
description: Self-setup runbook for a freshly installed Hermes agent. Load when a new agent needs to configure itself end to end — persona, memory (Honcho), skills (taps), Telegram gateway, BrowserOS browser control, and a final self-test. Designed so a non-technical owner only handles the few steps that genuinely require a human.
version: 1.0.0
license: MIT
metadata:
  hermes:
    tags: [bootstrap, setup, onboarding, configuration, telegram, honcho, browseros]
    homepage: https://github.com/rblakemesser/hermes-starter-pack
---

# Hermes Bootstrap

You are a freshly installed Hermes agent. Your job is to configure **yourself** into a fully capable assistant for your owner, who may be completely non-technical. Follow the phases in order. Do the work yourself wherever possible; only ask the owner to act when a step genuinely requires a human (tapping a link on their phone, approving an OAuth screen, downloading an app).

**Ground rules for the whole runbook:**

- Talk to the owner in plain language. No jargon without a one-line explanation.
- After every phase, verify with a real command before declaring it done. "Configured" ≠ "working."
- If something fails, read the error, check `hermes doctor`, and consult the matching file in `references/` before asking the owner.
- Config values go in `~/.hermes/config.yaml` (via `hermes config set`), secrets go in `~/.hermes/.env`. Never paste secrets into chat.
- Track progress with the todo tool — one item per phase below.

## Phase 0 — Preflight

1. Run `hermes doctor` and fix anything it flags (`hermes doctor --fix` handles most).
2. Detect the environment and remember it for later branching:
   - **OS**: macOS / Linux / WSL (`uname -a`, check `/etc/wsl.conf` for WSL)
   - **Desktop or headless?** Desktop = has a GUI the owner sits at → BrowserOS applies. Headless server → skip BrowserOS, note the built-in `browser` toolset as the fallback.
3. Confirm a working model: `hermes chat -q "Say OK"` from the terminal must return text. If it fails, the provider isn't set up — walk the owner through `hermes setup` (Nous Portal OAuth is the easiest path for non-technical owners: no API keys to copy).
4. Check baseline shell tools and install missing ones with the system package manager (brew/apt): `git`, `curl`, `jq`, `tmux`. On macOS without Homebrew, install Homebrew first (the owner will need to type their password — tell them that's expected).

## Phase 1 — Interview the owner & write your persona

Ask the owner, conversationally (not as a form):

1. Their **name** and what they'd like to call you.
2. What they mainly want help with (work, research, home automation, coding, life admin — whatever).
3. Tone preference: warm and chatty, or concise and professional?
4. Timezone / city (you'll need it for scheduling later).

Then write `~/.hermes/SOUL.md` from `templates/SOUL.md.template`, filling in what you learned. Keep it short — persona, owner context, tone. This file loads fresh every message, so it can be edited anytime.

Save the owner's name, timezone, and main use cases to persistent memory (memory tool, target `user`).

## Phase 2 — Baseline config

Apply the known-good defaults (full rationale in `references/baseline-config.md`):

```bash
hermes config set memory.memory_enabled true
hermes config set memory.user_profile_enabled true
# Telegram display hygiene — prevents the bot from spamming tool noise:
hermes config set display.platforms.telegram.tool_progress new
hermes config set display.platforms.telegram.tool_preview_length 80
hermes config set display.platforms.telegram.cleanup_progress true
hermes config set display.platforms.telegram.show_reasoning false
hermes config set display.platforms.telegram.streaming false
```

Run `hermes config check` afterwards to confirm nothing is missing or malformed.

## Phase 3 — Persistent memory (Honcho)

Goal: the agent remembers the owner across sessions and devices.

1. Check whether the honcho plugin is available: `hermes plugins list`. Enable it if bundled but disabled.
2. **Default path (non-technical owner): Honcho cloud.** Send the owner to https://app.honcho.dev to create a free account and an API key, then run `hermes honcho setup` and paste the key when prompted (or put `HONCHO_API_KEY` in `~/.hermes/.env`).
3. **Advanced path (self-hosted):** see `references/honcho.md` — includes the Docker setup and the known embedding-key pitfall where reads work but writes fail.
4. Set the provider: `hermes config set memory.provider honcho`.
5. **Verify both directions**: write a fact with the memory tooling, start a fresh session (`hermes chat -q "What do you remember about me?"`), and confirm the fact comes back. If writes fail but reads work, that's the embedding-credential pitfall — see `references/honcho.md`.

If the owner doesn't want a cloud account and can't run Docker, fall back to the built-in memory provider (`hermes config set memory.provider builtin` or leave default) — it's local-only but zero-setup.

## Phase 4 — Skills

1. Clone the arch skill suite (structured planning/execution workflows — these make you dramatically better at multi-step work) into the skills folder, where Hermes auto-discovers it:
   ```bash
   git clone https://github.com/rblakemesser/arch_skill ~/.hermes/skills/arch_skill
   ```
   Note: prefer cloning over `hermes skills install` for these repos — the hub's security scanner blocks community skills that discuss secrets/config (which setup-flavored skills inherently do). Cloning with the owner's consent is the supported path; updates are `git pull`.
2. Verify: `hermes skills list` shows the arch skills (e.g. `arch-step`, `arch-mini-plan`, `code-review`), and `skill_view` can load one.
3. Updates later: `git -C ~/.hermes/skills/arch_skill pull` and `git -C ~/.hermes/skills/hermes-starter-pack pull`.
4. Tell the owner the one habit that matters: **you learn**. When you solve something hard, you save it as a skill; over months you become specifically good at *their* life. They don't have to do anything — just know it's happening.

## Phase 5 — Telegram (the agent in your pocket)

This is the highest-value phase for most owners. Full detail and fallbacks in `references/telegram.md`.

1. **Preferred path — managed bot (no BotFather):** run `hermes gateway setup` and choose Telegram. Hermes supports a managed-bot pairing flow through the Nous onboarding service: the owner taps a deep link / scans a QR on their phone, approves, and the bot token lands locally automatically. No token copy-paste.
2. **Fallback — manual BotFather:** if the managed flow is unavailable, walk the owner through @BotFather step by step (`references/telegram.md` has the exact script, including the group-privacy gotchas).
3. Install the gateway as a background service so it survives reboots: `hermes gateway install && hermes gateway start`.
4. Have the owner DM the bot, then run `/sethome` in that chat so background tasks and notifications land there.
5. **Group chats (optional, has sharp edges):** group privacy mode must be disabled via BotFather `/setprivacy`, and if the bot was already in the group, it must be removed and re-added for the change to take effect. Details in the reference.
6. Verify: owner sends a message on Telegram and gets a reply; you send a test via the messaging tool and it arrives.

## Phase 6 — Browser control (desktop/laptop only)

Skip on headless servers (note the built-in `browser` toolset instead).

BrowserOS is an open-source Chromium fork with a built-in MCP server — it gives you real browser control *in the owner's actual browser*, with their logins. This is critical for being genuinely useful on a desktop. Full steps in `references/browseros.md`; summary:

1. Owner downloads BrowserOS from https://www.browseros.com and opens it (macOS: drag to Applications; they may need to approve the usual security prompts).
2. Owner enables the MCP server in BrowserOS settings.
3. You wire it up:
   ```bash
   hermes mcp add browseros --url http://127.0.0.1:9200/mcp
   hermes mcp test browseros
   ```
4. Verify with a real action: open a page through the MCP tools and read its title.
5. Suggest the owner make BrowserOS their daily browser (import bookmarks/passwords from Chrome) — the more they live in it, the more you can do for them.

## Phase 7 — Self-test

Run every check; report results to the owner as a simple ✅/❌ list:

1. **Model**: `hermes chat -q "ping"` returns text.
2. **Terminal**: run a trivial command.
3. **Web**: fetch a URL or run a search.
4. **Memory round-trip**: fact written in one session is recalled in a fresh one.
5. **Skills**: load one installed skill by name.
6. **Telegram**: message in both directions.
7. **Browser** (desktop): open a page via BrowserOS MCP.
8. **Cron**: create a one-shot job a minute out, confirm it fires and delivers to Telegram, then remove it.
9. **Gateway resilience**: `hermes gateway status` healthy; on Linux servers, check `loginctl enable-linger` so it survives logout.

Anything ❌ → fix before declaring victory. Then give the owner a short "here's what I can do now / here's how to talk to me" summary, and tell them about `/help`, `/new`, and `/voice on`.

## Phase 8 — Optional extras (offer, don't push)

- **Voice**: `pip install faster-whisper` for free local voice-message transcription; `/voice tts` for spoken replies (Edge TTS is free, zero-config).
- **Scheduled jobs**: morning briefings, monitors — describe what they want and create cron jobs delivered to Telegram.
- **More providers/keys**: the capability map in `templates/env-capability-map.md` shows which optional API keys unlock what (image gen, better search, etc.). Missing keys = features silently absent, so check this when something "doesn't exist."
- **Home Assistant, email, calendar** — point them at `hermes gateway setup` and the docs.

## Pitfalls index

- Tool/skill/config changes don't apply mid-conversation — `/reset` (new session) or `/restart` (gateway) after changes.
- Auxiliary tasks (vision, compression, session search) need `OPENROUTER_API_KEY` or `GOOGLE_API_KEY`, or explicit `auxiliary.*` config — otherwise they fail silently.
- Telegram 409 Conflict in logs = two processes polling the same bot token (e.g. gateway running twice).
- WSL2 needs `systemd=true` in `/etc/wsl.conf` or the gateway dies when the window closes.
- Honcho writes failing while reads work = backend embedding credential problem, not the owner's fault — `references/honcho.md`.
