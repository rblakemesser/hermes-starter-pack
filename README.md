# Hermes Starter Pack

Spin up a fully-loaded [Hermes Agent](https://hermes-agent.nousresearch.com) from zero — skills, persistent memory, Telegram, and browser control — even if you've never done anything like this before.

The trick: you do ~4 manual steps, then **the agent sets itself up** by following a runbook skill from this repo.

## What you end up with

- A Hermes agent on your machine with a personality you chose
- Persistent memory (Honcho) — it remembers you across sessions
- A Telegram bot that is *your agent in your pocket*, with full tool access
- Browser control via [BrowserOS](https://www.browseros.com) (desktop/laptop only)
- A curated skill library (the arch skill suite + Hermes core skills)
- A verified self-test proving everything actually works

## Prerequisites

- macOS or Linux (WSL works too)
- One of: a [Nous Portal](https://portal.nousresearch.com) account (easiest), or an API key for OpenRouter / Anthropic / OpenAI / etc.
- Telegram on your phone (optional but strongly recommended)

## Setup (the 4 manual steps)

```bash
# 1. Install Hermes
curl -fsSL https://raw.githubusercontent.com/NousResearch/hermes-agent/main/scripts/install.sh | bash

# 2. Pick your model/provider (Nous OAuth is the easiest: no API key juggling)
hermes setup

# 3. Clone this repo into your skills folder (Hermes auto-discovers it)
git clone https://github.com/rblakemesser/hermes-starter-pack ~/.hermes/skills/hermes-starter-pack

# 4. Start Hermes with the runbook loaded and hand over the keys
hermes -s hermes-bootstrap
```

Then tell it:

> Set yourself up. Follow the bootstrap skill end to end.

The agent will interview you briefly (name, what you want it for, personality), then configure memory, Telegram, browser control, and skills — asking you only when a step genuinely needs a human (e.g. tapping a link on your phone).

## What's in here

| Path | What it is |
|------|------------|
| `skills/hermes-bootstrap/SKILL.md` | The runbook a fresh agent follows to configure itself |
| `skills/hermes-bootstrap/references/` | Deep-dive guides: Telegram, Honcho memory, BrowserOS, baseline config |
| `skills/hermes-bootstrap/templates/` | SOUL.md persona template, .env capability map |

## Safety note

This runbook is executed by an AI agent with shell access. Read `skills/hermes-bootstrap/SKILL.md` yourself (or have a technical friend skim it) before running it, and prefer pinning to a commit you've reviewed. It only touches `~/.hermes/` and never sends your keys anywhere.

## Updating

```bash
git -C ~/.hermes/skills/hermes-starter-pack pull
```

(Why git instead of `hermes skills install`? The skills-hub security scanner — correctly — refuses community skills that discuss secrets, tokens, and config persistence, which is unavoidably what a setup runbook is about. Cloning is explicit owner consent; read before you run.)

---

Maintained by [@rblakemesser](https://github.com/rblakemesser). The arch skill suite lives at [rblakemesser/arch_skill](https://github.com/rblakemesser/arch_skill).
