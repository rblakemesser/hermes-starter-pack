# BrowserOS — Full Reference

## What and why

[BrowserOS](https://www.browseros.com) is an open-source Chromium fork with an agent layer and a local MCP server built in. Connecting Hermes to it gives the agent control of a *real* browser — the owner's actual logged-in sessions, bookmarks, history — not a sterile headless instance. On a desktop/laptop this is the single biggest capability unlock after Telegram: booking things, filling forms, reading sites that block scrapers, operating web apps the owner is logged into.

**Desktop/laptop only.** On a headless server, use the built-in `browser` toolset (local Chromium/Camofox) instead and skip this file.

## Install (owner does this part)

1. Download from https://www.browseros.com (macOS: open the .dmg, drag to Applications; Windows/Linux: run the installer).
2. First launch on macOS: approve the "downloaded from the internet" prompt. It looks and works like Chrome.
3. Offer: import bookmarks/passwords/extensions from their current browser (BrowserOS has an import flow). The more they live in it, the more the agent can do.
4. In BrowserOS settings, enable the **MCP server**. Default endpoint: `http://127.0.0.1:9200/mcp`.

## Wire up Hermes (agent does this part)

```bash
hermes mcp add browseros --url http://127.0.0.1:9200/mcp
hermes mcp test browseros
```

If the config needs timeouts (slow pages), the resulting config.yaml block should look like:

```yaml
mcp_servers:
  browseros:
    url: http://127.0.0.1:9200/mcp
    timeout: 120
    connect_timeout: 30
```

After adding: `/reload-mcp` in-session, or restart the gateway, for tools to appear.

## Verify with a real action

Don't trust `mcp test` alone. Open a page and read it back:

1. List pages/tabs via the BrowserOS MCP tools.
2. Open `https://example.com` in a new tab.
3. Read the page title or take a snapshot.

All three succeed → done.

## Pitfalls

- **MCP test fails / connection refused**: BrowserOS isn't running, or the MCP server toggle is off in its settings. It must be running for the tools to work — tell the owner to keep it open (or set it to launch at login).
- **Tools not visible to the agent**: MCP servers load at session start — `/reset` or `/reload-mcp` after adding.
- **Hidden windows**: BrowserOS supports hidden windows/tabs for background automation; screenshots don't work on hidden pages (show the page first).
- **Port conflicts**: if 9200 is taken (e.g. Elasticsearch), BrowserOS settings let you change the MCP port — update the Hermes config to match.
