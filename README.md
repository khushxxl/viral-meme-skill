# viral-meme — Claude Code skill

A Claude Code skill that generates short-form vertical (9:16) meme videos from a natural language prompt.

Calls the public API at [`viral-meme-server-production.up.railway.app`](https://viral-meme-server-production.up.railway.app) to compose a video from:

- a prompt (e.g. *"deploying to prod on a friday at 4:55pm"*)
- an OpenAI orchestrator (gpt-4o-mini) that picks viral text, gif anchor, sound, background scenery, and visual template
- a Giphy reaction GIF + a Pexels background + a local sound sting
- FFmpeg compose → returns a public mp4 URL

Returns N variations (1–10) sorted by a virality score with score badges.

## Install

```bash
mkdir -p ~/.claude/skills/viral-meme
curl -fsSL https://raw.githubusercontent.com/khushxxl/viral-meme-skill/main/SKILL.md \
  -o ~/.claude/skills/viral-meme/SKILL.md
```

Restart Claude Code (or open a fresh session). The skill registers automatically via the frontmatter and Claude will invoke it when you ask for a meme video.

## Usage

Explicit invocation:

```
/viral-meme deploying to prod on a friday at 4:55pm
```

Implicit (Claude matches the description and calls it on its own):

```
make me 3 anime versions of when ur ex finally moves on
```

## Options the skill maps from your prompt

| Option | Type | Notes |
|---|---|---|
| `prompt` | string (required) | Plain English description of the meme situation |
| `count` | int (1–10, default 5) | How many distinct variations to generate |
| `animeMode` | bool | Auto-set to true if the user mentions anime / JJK / Jujutsu Kaisen |
| `template` | `pov` \| `sigma` \| `brainrot` | Set only if the user names one explicitly |

## Response

Each variation comes back with a virality score (0–100), the rendered MP4 URL, the gif anchor used, the sound sting, and the visual template. Best-scoring video is first.

Render time: typically 8–25 seconds depending on `count`. Output mp4s auto-delete after ~1 hour.

## Related repos

- Server (private): `khushxxl/viral-meme-server` — Express + FFmpeg backend, deployed on Railway
- Client (private): `khushxxl/viral-meme-client` — Next.js playground + API docs

## License

MIT
