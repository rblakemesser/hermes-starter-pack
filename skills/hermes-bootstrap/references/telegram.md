# Telegram Setup — Full Reference

## Why Telegram first

It turns the agent into something the owner carries in their pocket: full tool access, voice messages, background-task notifications. For non-technical owners it's the main interface — the terminal becomes optional.

## Path A — Managed bot (preferred, no BotFather)

Hermes ships a managed-bot onboarding flow through the Nous setup service (`setup.hermes-agent.nousresearch.com`). Run:

```bash
hermes gateway setup
```

Choose Telegram → managed bot. The owner gets a deep link / QR code, opens it in Telegram on their phone, and approves. The bot is created under their account and the token is retrieved and stored locally automatically. **No token copy-paste, no BotFather.**

Then:

```bash
hermes gateway install   # background service, survives reboots
hermes gateway start
hermes gateway status    # confirm Telegram shows connected
```

Owner DMs the bot anything; once a reply arrives, have them (or you, via the chat) run `/sethome` in that DM so notifications and cron deliveries land there by default.

## Path B — Manual BotFather (fallback)

If the managed flow is down or the owner prefers their own bot. Walk them through this exact script — relay it one step at a time, don't dump it all at once:

1. In Telegram, search **@BotFather** (verified, blue check) and open it.
2. Send `/newbot`.
3. It asks for a **display name** — anything, e.g. "Ada".
4. It asks for a **username** — must end in `bot` and be globally unique, e.g. `ada_jsmith_bot`. If taken, try again.
5. BotFather replies with a token like `1234567890:AAExampleTokenString`. Have the owner copy it.

Get the token into config **without it transiting chat logs if possible** — best: owner pastes it into the `hermes gateway setup` prompt themselves, or edits `~/.hermes/.env`:

```
TELEGRAM_BOT_TOKEN=<token>
```

Then install/start the gateway as in Path A.

### Allowed users

By default anyone who finds the bot can talk to it. Lock it down: when the owner first DMs the bot, capture their numeric user ID from the logs (or use the pairing flow `hermes pairing list/approve`), and set:

```
TELEGRAM_ALLOWED_USERS=<their_numeric_id>
```

## Group chats — the privacy-mode swamp

Only do this if the owner wants the bot in a group. The gotchas, in order of how often they bite:

1. **Privacy mode**: by default bots in groups only see commands and replies. Disable: BotFather → `/setprivacy` → select the bot → **Disable**.
2. **The stale-membership trap**: if the bot was *already in the group* when privacy was changed, Telegram keeps the old behavior. Fix: **remove the bot from the group and re-add it.** This step is missed constantly.
3. Still silent? Temporarily make the bot a group **admin** — admins receive all messages regardless of privacy mode. If that fixes it, the issue is delivery, not Hermes.
4. **Forum groups (topics)**: addressing is `telegram:<chat_id>:<thread_id>`. Run `/sethome` *inside the desired topic* to target it for background delivery. The "General" topic is thread_id 1 and is often special-cased — prefer a named topic.
5. Hermes-side mention behavior is configurable — `TELEGRAM_REQUIRE_MENTION` (default false). For a group the owner shares with friends, requiring @mention is usually the right etiquette.

## Verification

1. Owner → bot: send "hello", expect a reply.
2. Bot → owner: send a message via the agent's messaging tool, confirm arrival.
3. Logs clean: `grep -i "error\|conflict" ~/.hermes/logs/gateway.log | tail`.

## Troubleshooting

- **409 Conflict** repeating in logs: two processes polling one token. Find and kill the duplicate (`hermes gateway status`, stray `hermes gateway run` in a terminal, or another machine using the same token).
- **Outbound works, replies don't**: verify token with Bot API `getMe`, check `getWebhookInfo` shows no webhook (polling and webhooks are mutually exclusive), confirm gateway service is actually running.
- **Gateway dies on SSH logout (Linux)**: `sudo loginctl enable-linger $USER`.
- **Gateway dies when WSL window closes**: set `systemd=true` under `[boot]` in `/etc/wsl.conf`, restart WSL.
- **Bot spams tool-call noise into chat**: apply the display settings from `references/baseline-config.md` and `/restart`.
