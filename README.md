# Happy Wan skill for Claude Code

**What it makes:** videos of 2 to 45 seconds with Alibaba's Happy Wan model: ads, sketches, one-take films through several places, talking scenes and action, with lip-synced dialogue in English, Hebrew or dozens of other languages, and the same faces and clothes from start to end. Claude plans the scene, writes a timed prompt using the official guides and tested transitions, shows you the price, makes a cheap 480p draft, checks the take and fixes it.

Part of the video pack: the entry repo [10d10s-day04-video-generation](https://github.com/guyaga/10d10s-day04-video-generation) explains which model to pick for what (Seedance, Kling 4.5, Happy Wan) and installs the ones you want.

## What you need
- **Claude Code** and **Node.js 18+**. `ffmpeg` is optional (for checking clips).
- **One video provider**, any of these:

| Provider | How to connect | Happy Wan price |
|---|---|---|
| fal | genmedia CLI (`genmedia setup`) or a `FAL_KEY` | $0.05 / $0.10 / $0.20 per second at 480p / 720p / 1080p |
| Pika | `PIKA_API_KEY` (no CLI) | the same |
| Higgsfield | `higgsfield auth login` (CLI) or `HF_API_KEY` | credits on your plan |

A 5-second 480p draft costs about $0.25; a 45-second 1080p final about $9. The skill always shows the price and waits for your yes.
- For pictures of characters, places and products: an image skill such as Nano Banana 3 or GPT Image 2.5, or your own photos.

## Install
Paste this into Claude Code:

```
Install the happy-wan skill: clone https://github.com/guyaga/happy-wan into ~/.claude/skills/happy-wan (if the folder already exists, run git pull inside it instead). Then run node ~/.claude/skills/happy-wan/setup.mjs and walk me through connecting one provider from what it prints.
```

The setup check lists what is installed and connected and the next step in plain words. `node setup.mjs --install` installs the fal (genmedia) and Higgsfield CLIs for you. Keys can go in `~/.claude/skills/happy-wan/.env` (copy `.env.example`); keys are never printed.

## First requests to try
- "Make an 8-second Happy Wan clip from this photo: she looks up and says 'Same as yesterday?'"
- "Write a 30-second one-take Happy Wan ad for my coffee brand, three places joined by dives through a raindrop and a phone screen. Show me the prompt and the price first."
- "Turn this storyboard (handoff.json) into Happy Wan clips, 480p drafts first."
- "Review this Happy Wan prompt and tell me what will fail."
- "The cup changes colour at 6 seconds in shot2.mp4. Fix only that."

## What's inside
| File | What it does |
|---|---|
| `SKILL.md` | The workflow: idea, dialogue, reference sheets, prompt formula, transitions, consistency, submit, judge, fix |
| `video.mjs` | Runner: `price`, `run` (shows the price and stops unless `--yes`), `status`. Saves every job in `jobs.json` and never submits the same name twice |
| `setup.mjs`, `lib/connect.mjs` | Setup check for fal, Pika and Higgsfield, CLI first, key as fallback |
| `references/prompting.md` | The official Alibaba, Pika and Mage guides, condensed |
| `references/transitions.md` | One-take transitions that worked and failed in tests |
| `references/edit-extend.md` | Edit, extend, audio and video references on each provider |
| `references/finishing.md`, `references/providers.md` | Titles, upscaling, longer films; endpoints and prices |
| `examples/` | Three full prompts to adapt |

## Works with
- **storyboard-studio** plans a multi-scene film and writes `<project>/handoff.json`; this skill runs each scene.
- **H3 Lip-Sync with Happy Wan** is a separate skill for lip-syncing to a recorded Hebrew voice track. This skill lets the model voice the lines you write.
