# Installing the UpRock MCP server (for AI agents such as Cline)

UpRock is a hosted (remote) MCP server. There is nothing to clone, build or run: you add one entry to the MCP settings and the tools appear.

## 1. Get an API key

Ask the user for their UpRock API key. If they don't have one, they create it at https://uprock.ai/app/api-keys after signing up at https://uprock.ai. Never invent a key, and never write the key anywhere except the MCP settings entry below.

## 2. Add the server

Add this entry under `mcpServers` in the MCP settings file (for Cline: `cline_mcp_settings.json`, opened from MCP Servers → Configure → Configure MCP Servers). Replace `YOUR_API_KEY` with the user's key:

```json
{
  "mcpServers": {
    "uprock": {
      "type": "streamableHttp",
      "url": "https://mcp.uprock.ai/mcp",
      "headers": { "Authorization": "Bearer YOUR_API_KEY" },
      "timeout": 120,
      "disabled": false
    }
  }
}
```

- `type` must be `streamableHttp`. Without it Cline uses the older SSE transport, which doesn't work with this URL.
- `timeout` is in seconds. A fresh page fetch can take 10 to 40 seconds or more; the default 60 can cut it off.
- Keep any other servers already in the file.

For the Cline CLI (`npm install -g cline`), which keeps its own settings in `~/.cline/data/settings/cline_mcp_settings.json`, with the key exported as `UPROCK_API_KEY`:

```bash
cline mcp add uprock https://mcp.uprock.ai/mcp --transport streamableHttp --header "Authorization: Bearer $UPROCK_API_KEY" --yes
```

The double quotes let your shell put the key in, so it isn't typed into your history. `cline mcp add` writes no `timeout`, so open that file and add `"timeout": 120` to the `uprock` entry.

## 3. Check it works

The `uprock` server should list these tools: `crawl_fetch`, `resource_fetch`, `web_research`, `verify` (and its older name `sweep`), `video_search`, `video_read`, `video_summary`.

Then run one call (it uses one credit):

```text
Use the uprock crawl_fetch tool to load https://example.com from Germany and tell me the page title.
```

The page title is "Example Domain". A result that says an API key is required means the `Authorization` header is missing or the key is wrong.

## What it costs

Each page crawled uses one credit from the user's prepaid UpRock balance; web research, verify and video search have their own prices. See https://uprock.ai/pricing. Tell the user before running large batches.
