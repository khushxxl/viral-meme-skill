---
name: viral-meme
description: Generate short-form vertical (9:16) meme videos from a natural language prompt. Use when the user asks to create a meme video, viral video, TikTok-style clip, Reels-style clip, or POV meme. Returns N variations with virality scores.
argument-hint: [prompt]
allowed-tools: Bash
---

Generate viral meme videos by calling the deployed Viral Meme Server API.

## Endpoint

`POST https://viral-meme-server-production.up.railway.app/api/generate`

## Steps

1. Identify the user's intent. Required: a natural-language prompt describing the situation. Optional from the user's message:
   - **count** — how many versions (1–10, default 5). If user says "just one" or "a video" → 1. If they say "5 versions" / "a few" → 5.
   - **animeMode** — boolean. Set true if user says "anime", "JJK", "Jujutsu Kaisen", or asks for anime-style.
   - **template** — `pov`, `sigma`, or `brainrot`. Set only if user explicitly names one. Otherwise omit (server picks).

2. Call the API with curl. Always pipe through `jq` if available so the URLs are easy to extract:

```bash
curl -s -X POST https://viral-meme-server-production.up.railway.app/api/generate \
  -H "Content-Type: application/json" \
  -d '{"prompt": "<USER PROMPT>", "count": <N>, "animeMode": <BOOL>}'
```

3. Parse the response. Shape:

```json
{
  "success": true,
  "count": 5,
  "requested": 5,
  "videos": [
    {
      "url": "https://viral-meme-server-production.up.railway.app/videos/abc.mp4",
      "id": "abc",
      "duration": 7,
      "template": "pov",
      "text": "POV: when ur ex finally moves on",
      "sound": "sad",
      "formula": "pain_bait",
      "gif_query": "kim kardashian crying",
      "virality": 97,
      "virality_breakdown": { "text": 25, "gif": 30, "sound": 20, "coherence": 15, "duration": 7 },
      "prompt": "<original>",
      "index": 0
    }
  ],
  "timing_ms": 8421
}
```

4. Reply to the user with:
   - The top video URL (videos are pre-sorted by virality, best first)
   - The virality score and a one-line breakdown of why this version was picked (text, gif, sound)
   - The remaining URLs as a numbered list ranked by score, each with its score badge
   - Total render time

## Notes

- Generation takes 8–25 seconds depending on count. Don't poll — the API blocks until all variations are ready.
- The server caches videos at the returned URL for ~1 hour, then auto-deletes.
- If the API returns `success: false`, surface the `error` field directly.
- Partial failures: if `failed > 0`, mention how many slots failed but show the ones that succeeded.

## Examples

**User:** "make me a meme video about deploying to prod on a friday"
→ count=5 (default), animeMode=false, prompt="deploying to prod on a friday"

**User:** "give me 3 anime versions of when ur ex moves on"
→ count=3, animeMode=true, prompt="when ur ex moves on"

**User:** "generate a sigma video of waking up at 4am to grind"
→ count=5 (default), template="sigma", prompt="waking up at 4am to grind"

## Health check

Before generating, you may sanity-check the server is up:

```bash
curl -s https://viral-meme-server-production.up.railway.app/health
```

Expect: `{"ok":true}`. If it doesn't respond, tell the user the server is down rather than retrying.
