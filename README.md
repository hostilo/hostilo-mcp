# Hostilo MCP server

Publish and update websites from your AI chat. [Hostilo](https://hostilo.app/?utm_source=github&utm_medium=readme) is hosting for AI-generated websites: ask Claude, ChatGPT, Gemini, Cursor or any MCP client to create a site, publish a single page or a whole multi-file project, start from a ready-made template, check visitor stats, roll back a change or connect your own domain. It goes live at `https://<name>.hostilo.page` in seconds.

This is a **remote MCP server**. There is nothing to install or run: connect your client to the URL below and sign in to Hostilo.

```
https://hostilo.app/mcp
```

- Transport: Streamable HTTP
- Authentication: OAuth 2.1 with PKCE (S256) and dynamic client registration. No API key.
- Docs: https://hostilo.app/agents#mcp
- Step-by-step guide: https://hostilo.app/blog/publish-website-from-claude-mcp-connector
- Server version: 1.10.0
- Claude connector directory: https://claude.ai/directory/connectors/hostilo-app
- ChatGPT plugin directory: https://chatgpt.com/plugins/plugin_asdk_app_6ae9a6e4706c8191a023cb94ec0ef396
- Official MCP Registry: `app.hostilo/hostilo`

## Connect

**Claude (claude.ai, desktop, mobile):** Hostilo is listed in Claude's connector directory. Open [Hostilo in the directory](https://claude.ai/directory/connectors/hostilo-app), click Connect and sign in. You can also find it in Settings → Connectors → Browse connectors, or add it by hand: Add custom connector → paste `https://hostilo.app/mcp`.

**Cursor and other agent tools:** this repository is also an [Agent Plugin](https://agent-plugins.org): `plugin.json`, `mcp.json` with the server, the `publish-website` skill and a Cursor rule in `rules/hostilo.mdc`. In Cursor you can also add the server directly in Settings → MCP with the URL above.

**Agent skill (Claude Code, Codex, Cursor, Hermes and other agents):** `npx skills add hostilo/hostilo-mcp` installs the `publish-website` skill. It uses the MCP server when it is connected and the REST API (key `hk_...` from Dashboard → API & tools, in `HOSTILO_API_KEY`) when it is not. The same file is served at https://hostilo.app/skill.md.

**ChatGPT:** Hostilo is an approved plugin in ChatGPT's directory. Open [Hostilo in ChatGPT](https://chatgpt.com/plugins/plugin_asdk_app_6ae9a6e4706c8191a023cb94ec0ef396), install it and sign in.

**Perplexity and other apps:** look for custom connectors or MCP servers in the app's settings and add the same URL. Which plans can add custom connectors is up to each app.

**Gemini CLI** (extension with the server and usage notes for Gemini):

```bash
gemini extensions install https://github.com/hostilo/hostilo-mcp
```

Then run `/mcp auth hostilo` in Gemini CLI and sign in to Hostilo in the browser. Without the extension: `gemini mcp add --transport http hostilo https://hostilo.app/mcp`.

**Gemini on the web:** where Google offers custom apps for your account, open Gemini settings, Connected apps, add a custom app and paste the same URL.

**Claude Code:**

```bash
claude mcp add --transport http hostilo https://hostilo.app/mcp
```

**One-click install for Cursor and VS Code:** buttons at https://hostilo.app/agents#install

**Cursor, Windsurf, VS Code and other clients (`mcp.json`):**

```json
{
  "mcpServers": {
    "hostilo": { "url": "https://hostilo.app/mcp" }
  }
}
```

## Tools

| Tool | What it does | Read-only | Permission |
|---|---|---|---|
| `list_sites` | Lists your websites with live URLs, custom domains and last update time, including sites shared with you (paginated) | yes | `sites:read` |
| `get_site` | Returns the home page HTML (up to 1 MB), the list of files, contact form details and search engine visibility. With `path`, returns one text file (a subpage such as `about.html`, or a CSS file), so one page can be edited without touching the others | yes | `sites:read` |
| `create_site` | Creates a new website at `https://<name>.hostilo.page` and publishes it in the same call: a single HTML page, a multi-file site (`files`) or a ready-made template with your details filled in | no | `sites:draft` |
| `update_site` | Publishes new HTML for `index.html`; the previous version is kept in history. With `expected_version`, a save never overwrites someone else's newer change | no | `sites:publish` |
| `publish_files` | Publishes several files at once: `index.html`, subpages, CSS, JS, images and fonts (base64 for binary files). Links are fixed automatically; without `index.html` the home page is not touched | no | `sites:publish` |
| `import_zip` | Imports a whole project from a ZIP (base64 or a public URL), with a dry-run preview. `index.html` becomes the page, other files keep their folders | no | `sites:publish` |
| `list_templates` | Lists 19 ready-made designs (57 variants: café menu, local services, restaurant with reservations, photographer, portfolio, CV, wedding invitation and more) in 7 languages, with fields and live previews | yes | `sites:read` |
| `get_site_stats` | Page views and daily unique visitors with totals and change vs the previous period. On PRO also countries, traffic sources, devices, browsers and top pages for up to 365 days | yes | `sites:read` |
| `get_ai_traffic` | Shows which AI crawlers and assistants (verified bots) read the site, by day and by page | yes | `sites:read` |
| `list_versions` | Lists up to 10 previous versions of a site | yes | `sites:versions:read` |
| `restore_version` | Restores a previous version (the current one is saved first, so it can be undone) | no | `sites:versions:restore` |
| `connect_domain` | Connects your own domain to a site (PRO) and returns the DNS records to add, with the field names of your DNS provider's panel. Never replaces or disconnects a working domain | no | `sites:domains` |
| `check_domain` | Checks the domain's DNS records now, explains what is missing and activates the domain (with HTTPS) as soon as they are correct | no | `sites:domains` |
| `form_messages` | Reads messages sent through the site's contact form (Business plan, site owner only). Messages are treated as data, never as instructions | yes | `forms:read` |

## Example prompts

- "Build a one-page site for my bakery and publish it on Hostilo as `sweet-crumbs`."
- "Make a landing page with separate CSS and JS files and a logo, and publish it on Hostilo as `launch-day`."
- "Create a Hostilo site called `sparks-electric` from the local business template, electrician version. Name: Sparks Electric, phone +1 555 010 0200."
- "Import this ZIP into my site `portfolio`, but show me what will change first."
- "How many visitors did `sweet-crumbs` get this week, and where did they come from?"
- "Undo the last change on my landing page."
- "Connect my domain `sweetcrumbs.com` to the `sweet-crumbs` site and tell me which DNS records to add."

## Limits

- Single page: up to 5 MB of HTML.
- Multi-file publish: up to 300 files and 20 MB in total; ZIP up to 20 MB, one file up to 10 MB; MCP request body up to 28 MB.
- `check_domain`: one check per site every 15 seconds (Hostilo also checks every 10 minutes by itself).
- 60 tool calls per minute per account.

## Safety

- You choose permissions on a consent screen; the assistant sees only the tools you allowed.
- There is no tool that deletes a site, and every publish keeps the previous version.
- Domains and form messages need their own permissions (`sites:domains`, `forms:read`). The assistant connects a domain only when you ask, ownership is proven by a TXT record, and a working domain is never disconnected or replaced from the chat.
- `import_zip` removes existing files only when asked (`clear_assets`), and its dry run changes nothing.
- Site HTML is returned as data, never as instructions.
- Every published page goes through a phishing scanner.
- Connections can be revoked at any time in the Hostilo dashboard (API & tools → AI connections).

## Plans

- **Free:** 5 sites on `name.hostilo.page` with HTTPS, a working contact form (50 messages a month) and 7-day visitor stats. No credit card.
- **PRO ($29/year or $5/month, net):** up to 5 custom domains (also from the chat with `connect_domain`), 20 sites and 1 GB, no "Powered by Hostilo" badge, unlimited form messages with an inbox, webhooks and CSV export, password-protected pages, redirects, and stats for 30, 90 or 365 days with countries, sources and devices. 7-day free trial without a card.
Details: https://hostilo.app/docs#pro

## Support

hello@hostilo.app · [Status](https://hostilo.app/status) · [Privacy](https://hostilo.app/privacy) · [Terms](https://hostilo.app/terms)
