---
name: video
description: Search public video (YouTube, TikTok and other platforms) by meaning and read what happens at a moment, with time stamps. Use when the answer is shown or said in a video, or the user asks to find a video moment, a clip, or what a video says or shows at a given time.
---

# UpRock: Video search

Find the moment in public video where something is shown or said, then read that moment in full.

## How to do it

1. Call the `uprock` MCP tool **`video_search`** with:
   - `query`: what happens in the moment, in plain language (required). Describe the scene or what is said, not just keywords.
   - `unique_videos`: `true` (default) for one best moment per video; `false` for several moments from the same video.
   - `url`: search inside one video. Add `where`: `said` for spoken words, `shown` (default) for what is on screen.
   - `order_by_recency`: `true` to put the newest videos first.
   - `published_after` / `published_before`: unix timestamps (seconds, UTC) to limit by publish date.

2. Results come back best-first, up to 10. Each has `url`, `title`, `source` (e.g. `youtube`, `tiktok`), `published_at`, `score`, the moment's `t0` and `t1` in seconds, and a `transcript` excerpt when there is speech.
   - Judge relevance from the title and transcript, not the score alone. Search only covers indexed video, so if nothing fits, say so instead of stretching a weak match.

3. To read a moment, call **`video_read`** with the hit's `url`, `t0` as `start_s` and `t1` as `end_s`.
   - It returns the transcript in timestamped sentences, plus saved notes on what is on screen where no one speaks (`visuals`: `text` for notes everywhere, `none` to leave them out).
   - A long range comes back in parts: call again with the `start_s` the response gives.
   - Only set `include_images` to `hero` if you can view images.

   For a whole video, call **`video_summary`** with its `url`: an overview, then each chapter with its time range. If the summary isn't written yet, you get a topic outline; work from that. If the video isn't indexed yet, start here too: `video_read` won't add it, `video_summary` may, and says what to do next.

   If either tool returns the video's details but no text, your client dropped it. Say so, and use the `transcript` excerpts from `video_search` with the video's `url`.

4. Answer with the video title and link, the time stamp (e.g. 1:15–1:45), and what happens there.

## Notes
- Quote transcripts as what the video appears to say; they can contain errors. Don't quote `video_summary`: an LLM wrote it.
- Each call uses credits; avoid running many near-identical searches.
