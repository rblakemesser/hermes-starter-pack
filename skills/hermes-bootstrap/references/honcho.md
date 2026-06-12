# Honcho Memory — Full Reference

## What it is

Honcho is a memory backend that builds a persistent model of the owner from conversation — facts, preferences, patterns — and makes it queryable. With `memory.provider: honcho`, Hermes injects relevant context automatically and exposes memory tools (profile, search, reasoning, conclusions).

## Path A — Honcho cloud (default for non-technical owners)

1. Owner creates a free account at https://app.honcho.dev and generates an API key.
2. Run `hermes honcho setup` and choose cloud (`api.honcho.dev`); paste the key when prompted — or set `HONCHO_API_KEY` in `~/.hermes/.env`.
3. `hermes config set memory.provider honcho`
4. `hermes honcho status` to confirm.

State lives in `~/.hermes/honcho.json` (base URL, workspace, host mappings).

## Path B — Self-hosted (Docker)

For owners who want memory fully local. Requires Docker.

1. Clone the Honcho repo (e.g. to `~/.local/src/honcho`) and use its docker-compose.
2. **Critical pitfall — the embedding key**: the Honcho *backend* needs its own LLM credential for embeddings, separate from anything Hermes has. In `honcho/.env`:
   ```
   LLM_OPENAI_API_KEY=<an OpenAI key>
   LLM_EMBEDDING_PROVIDER=openai
   ```
   Do **not** switch `LLM_EMBEDDING_PROVIDER` to another provider unless you've verified the backend supports an embedding model path for it — `openrouter` is a known way to get `invalid model ID` errors.
3. `docker compose up -d api deriver`
4. Health check: `curl http://127.0.0.1:8000/health` (or whatever port compose exposes).
5. `hermes honcho setup` → local, point at the base URL.

## The classic failure mode: reads work, writes fail

Symptom: profile/search/context queries succeed, but saving a conclusion returns a generic "Failed to save conclusion."

This is almost always **backend** embedding configuration, not Hermes:

- Reads can succeed without embeddings; conclusion writes need them.
- Hermes having `OPENAI_API_KEY` in its own env does NOT help — the Honcho service needs the key in *its* env (step 2 above).
- Check the Honcho service logs for embedding failures or `invalid model ID`.
- Fix the backend `.env`, restart `api` and `deriver` containers, retry the write.

## Verification (always do both directions)

1. Write: save a distinctive fact ("owner's favorite test fruit is kumquat").
2. Read in a **fresh session**: `hermes chat -q "what's my favorite test fruit?"` — the fact should surface.
3. If using the memory tools directly: profile read + conclusion write + search for the conclusion.

## Fallback

No cloud account, no Docker → built-in memory provider. Local-only, simpler model, zero setup. `hermes memory setup` / leave `memory.provider` at default. The owner can upgrade to Honcho later without losing the built-in notes.
