# UpRock

The `uprock` MCP server fetches the live web from real phones and computers in 60+ countries, searches several engines at once, checks a site from many regions, and searches public video by moment.

## When to use it

- A normal fetch is blocked, rate limited or returns a bot-check page: use `crawl_fetch`.
- The answer depends on where the reader is (local prices, local search results): pass `country` to `crawl_fetch`, or `suggested_countries` to `web_research`.
- You need search results from more than one engine or country: `web_research`.
- You need to know whether a site loads, and how fast, from several regions: `verify`.
- The answer is inside a video, not in text: `video_search`, then `video_read` on the best hit with its `url`, `t0` as `start_s` and `t1` as `end_s`. For a whole video, `video_summary`.

## How the tools fit together

`crawl_fetch` returns a short summary with `crawl://` resource links to the stored markdown and HTML. Call `resource_fetch` on the markdown link to read the page in full.

## Cost

Each call spends prepaid credits from the user's UpRock API key: one credit per page crawled, with web research, verify and video search priced separately (https://uprock.ai/pricing). Tell the user before running large batches. A result saying the key is missing or invalid means the UpRock API key setting is empty or wrong.
