# pi-venice-video

Venice video-generation extension for the [pi coding agent](https://github.com/earendil-works/pi).

Registers:

- **`venice_generate_video(prompt, ...)`** — live catalog + variant resolution, `POST /video/quote` cost gate, `POST /video/queue`, async polling, container magic verification, `/uploads/<uuid>.mp4` persistence + `ffmpeg` poster `.jpg`.
- **`venice_video_result(queue_id, ...)`** — collects a timed-out job using its private record in `~/.config/acb/video-jobs/`, including any pre-signed `download_url`. It can also read legacy `video-jobs.json` entries.
- **`/videogen`** — slash command for direct generation without an LLM turn (`-m`, `-d`, `-a`, `-r`, `-i`, `-e`, `-c`, `-y`).
- **`/videomodel`** — live `/models?type=video` picker writing `~/.config/acb/video-model`.

## Cost & safety

- Every generation calls `POST /video/quote` first.
- Enforces `max_cost` (default `$1.00 USD`, overridable via `max_cost` param, `VENICE_VIDEO_MAX_USD`, or `-c`/`-y` on `/videogen`).
- Queue/retrieve/complete use the same Venice credential for each job, even if the ACB Venice key pool rotates while it renders. Only a fingerprint is saved, not the key. If that credential is gone, restore it to collect the job. Legacy jobs have no fingerprint and use the configured caller key; after an earlier pool failover, this may not be the original key.
- The Venice key pool owns 429 failover for quote/queue. The video extension does not repeat a quote or queue after a final 429.
- `PI_VIDEO_MAX_BYTES` defaults to 200 MiB. When ACB storage quota is configured, the extension reserves the video size before streaming it into `/uploads/` (the full cap if the decoded size isn't known).
- Default model is `minimax-h3-chili-text-to-video` (uncensored, 768P, 4s–15s, native audio).

## Checks

```bash
npm install
npx tsc --noEmit
npx vitest run
```
