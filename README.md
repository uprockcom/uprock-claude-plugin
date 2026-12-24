# UpRock for Claude Code, Grok Build, Cursor, Gemini CLI and Cline

**Scrape, search, crawl, and verify the web from a real global device network, and search public video by moment.**

UpRock turns any website into clean, LLM-ready markdown — with real-browser rendering and per-country geo placement — searches the web across multiple engines and regions at once, and tests uptime and performance from **real devices worldwide**. It includes an autonomous research agent: describe the data you need in plain language and it finds, navigates, and extracts it across multiple sites.

Unlike datacenter-proxy scrapers, UpRock runs on a distributed network of real mobile and desktop devices around the globe. Place a crawl or search in a specific region to see exactly what locals see.

## Capabilities

| Command | What it does |
| --- | --- |
| `/uprock:scrape` | Extract a single page as clean markdown (JS rendering, geo placement). |
| `/uprock:crawl` | Crawl multiple pages of a site and return their content as markdown. |
| `/uprock:search` | Search the web across multiple engines and countries, deduplicated. |
| `/uprock:sweep` | Test a URL's uptime & performance (Core Web Vitals) from real devices across regions. |
| `/uprock:video` | Find the moment in public video where something is shown or said, with time stamps, and read it. |
| `/uprock:agent` | Describe the data you need — the agent autonomously searches, fetches, and extracts it. |
| `/uprock:setup` | Configure your API key and verify everything works. |

You can also just ask in plain language — "scrape this URL", "search the web for X", "is my site up worldwide?", "find a video that shows X" — and Claude will use the UpRock tools directly.

## For Solana agents

Agents that trade, price tokens or run prediction markets need to see what happens off-chain as it happens: a listing, an exploit, an election result. UpRock gives them the live web. `web_research` searches several engines at once from the countries you pick, and `crawl_fetch` reads the pages it finds in a real browser and returns markdown.

Try it:

```
Search the web for this week's Solana news, then crawl the best source
and list the headlines with their dates.
```

On 29 Nov 2026 the search returned solana.com/news, and the crawl read it from a device in the US: Breakpoint 2026 coverage dated 18 to 23 Nov.

The network behind it is a DePIN network on Solana. People in more than 60 countries share spare capacity on their phones and computers and earn UPT, an SPL token on Solana (mint `UPTx1d24aBWuRgwxVnFmX4gNraj3QGFzL3QqBgxtWQG`), for the work their devices do. You can pay with UPT too: swap it for credits in your uprock.ai account and every tool costs 20% less than by card. See [Buy UPT](https://uprock.ai/buy-upt).

## Setup

1. **Install** straight from this repo, in Claude Code:
   ```
   /plugin install uprock --marketplace uprockcom/uprock-claude-plugin
   ```
   or from a terminal: `claude plugin install uprock --marketplace uprockcom/uprock-claude-plugin`. (From another marketplace that lists it: `/plugin install uprock@<marketplace>`.)
2. **Get your API key** at **https://uprock.ai**: sign up, then create a key at **https://uprock.ai/app/api-keys**.
3. When prompted at install/enable, paste your key into **UpRock API Key**. (Or later: `/plugin` → **uprock** → **Configure**.) It is stored securely in your OS keychain and injected into the MCP connection automatically — never written to a file.
4. Run `/uprock:setup` to smoke-test the connection.

### Grok Build

The same plugin works in [Grok Build](https://docs.x.ai/build/overview). Grok doesn't prompt for plugin options, so it reads your key from the `UPROCK_API_KEY` environment variable instead.

1. **Install:**
   ```
   grok plugin install https://github.com/uprockcom/uprock-claude-plugin --trust
   ```
2. **Get your API key** at **https://uprock.ai/app/api-keys** and export it in the shell you start Grok from:
   ```
   export UPROCK_API_KEY=your-key
   ```
3. Start `grok` and open `/mcps`: `uprock` should show as ready.

Grok reads its own manifest in `.grok-plugin/`, which points at `.grok-plugin/mcp.json` (`Authorization: Bearer ${UPROCK_API_KEY}`). Claude Code ignores that folder and keeps using `.mcp.json` with the keychain option. The **MCP Base URL** option is Claude Code only.

### Cursor

The `.cursor-plugin/` manifest makes this repo a Cursor plugin: the UpRock MCP server (`.cursor-plugin/mcp.json`, `Authorization: Bearer ${UPROCK_API_KEY}`), the skills in `skills/` and the commands in `commands/`. It declares one variable, `UPROCK_API_KEY`.

- **Cursor CLI:** clone this repo, export your key, and pass the folder:
  ```
  export UPROCK_API_KEY=your-key
  cursor-agent --plugin-dir ./uprock-claude-plugin
  ```
- **From a team marketplace:** a team admin sets `UPROCK_API_KEY` once in the Cursor dashboard (**Plugins & MCPs** → **Configure variables**), and that one key, with its credit balance, applies to everyone who installs the plugin from that marketplace (Cursor's plugin docs).
- **Cursor app, local copy:** put the clone in `~/.cursor/plugins/local/uprock` and run **Developer: Reload Window** (Cursor's plugin docs). We tested the CLI above, not this path.

### Gemini CLI

```
gemini extensions install https://github.com/uprockcom/uprock-claude-plugin
```

`gemini-extension.json` adds the UpRock MCP server and asks for your **UpRock API key** as an extension setting (change it later with `gemini extensions config uprock`). A `UPROCK_API_KEY` already in your environment works too. Gemini CLI also loads `GEMINI.md` (when to use which tool) and the skills in `skills/`. Check with `gemini mcp list`: `uprock` shows as connected. It connects without a key too; tool calls are what need it.

### Cline

[`llms-install.md`](llms-install.md) has the steps Cline (or any agent) follows to add the server: one entry in `cline_mcp_settings.json` with `"type": "streamableHttp"` and your key in the `Authorization` header.

### Self-hosted / staging
Set the **MCP Base URL** plugin option to point at a different UpRock MCP host (default: `https://mcp.uprock.ai`). The plugin connects to `<base>/mcp` and sends your key in an `Authorization: Bearer` header.

## How it works

This plugin bundles UpRock's hosted **MCP server** (Streamable HTTP). It connects to `https://mcp.uprock.ai/mcp` and sends your API key in an `Authorization: Bearer` header, filled in by Claude Code's `${user_config.api_key}` substitution. The key never goes in the URL, so it stays out of `claude mcp list`, logs and screenshots. The tools appear natively in Claude Code:

- `crawl_fetch` — fetch a URL through the device network (returns markdown + HTML as `crawl://` resources)
- `resource_fetch` — read the full content of a `crawl://` or `sweep://` resource
- `web_research` — multi-engine, multi-region web search
- `verify` — multi-region uptime & performance test (`sweep` is its old name and still works)
- `video_search` — find moments in public video by meaning, with time stamps
- `video_read` — read a stretch of one video: timestamped transcript plus on-screen notes
- `video_summary` — sum up one video chapter by chapter

The slash commands above are thin orchestration layers over these tools.

## Privacy & security

- Your API key is stored in the OS keychain (Claude Code `sensitive` user config), never committed or written to project files.
- In Grok Build, the key comes from your `UPROCK_API_KEY` environment variable. The plugin doesn't store it.
- In Cursor, the key is the plugin's `UPROCK_API_KEY` variable: your environment for the CLI, or a team-wide value an admin sets in the dashboard (one key and credit balance for the whole team). In Gemini CLI, it's an extension setting (marked sensitive, kept in the system keychain) or your environment. Neither is written into this repo.
- Requests are made to your configured UpRock MCP host only.

## Links

- Website & signup: https://uprock.ai
- API keys: https://uprock.ai/app/api-keys
- Buy UPT: https://uprock.ai/buy-upt
- n8n community node: https://github.com/uprockcom/n8n-nodes-uprock
- Support: developer@uprock.com

## License

MIT © UpRock
