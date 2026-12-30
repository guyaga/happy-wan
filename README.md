# Happy Wan skill for Claude Code

**What it makes:** videos of 2 to 45 seconds with Alibaba's Happy Wan model: ads, sketches, one-take films through several places, talking scenes and action, with lip-synced dialogue in English, Hebrew or dozens of other languages, and the same faces and clothes from start to end. Claude plans the scene, writes a timed prompt using the official guides and tested transitions, shows you the price, makes a cheap 480p draft, checks the take and fixes it.

Part of the video pack: the [video pack entry repo](https://github.com/guyaga/10d10s-day04-video-generation) explains which model to pick for what (Seedance, Kling 4.5, Happy Wan) and installs the ones you want.

## At a glance

- **What it makes:** MP4 video clips of 2 to 45 seconds with Happy Wan, with lip-synced dialogue in English, Hebrew or other languages and the same faces and clothes from start to end.
- **Good for:** a one-take 20-45 second ad through several places; a talking scene from a photo; a short sketch with Hebrew dialogue; fixing one wrong moment in a clip without remaking the whole film.
- **Models and tools:** Happy Wan (Alibaba) through fal, Pika or Higgsfield (any one), ffmpeg for checking clips (optional). Pictures of characters and places from an image skill (Nano Banana 3 or GPT Image 2.5) or your own photos.
- **What you need:** Node.js 18+ and one provider. fal, CLI first: `irm https://genmedia.sh/install.ps1 | iex` (Windows) or `curl -fsSL https://genmedia.sh/install | sh` (Mac/Linux), then `genmedia setup`; or `FAL_KEY`. Higgsfield: `npm i -g @higgsfield/cli`, then `higgsfield auth login`; or `HF_API_KEY`. Pika: `PIKA_API_KEY` (no CLI). `node setup.mjs` shows what is connected; `node setup.mjs --install` installs the CLIs.
- **Cost:** $0.05 / $0.10 / $0.20 a second at 480p / 720p / 1080p on fal or Pika (about $0.25 for a 5 s 480p draft, about $9 for 45 s at 1080p); credits on a Higgsfield plan. The price is shown before anything is paid.
- **Time:** about 2 minutes for a 5 s 480p draft; 7-12 minutes for 21-30 s; about 16 minutes for 45 s.
- **Works with:** storyboard-studio (scene handoff), h3-lipsync (your own recorded voice), nano-banano-pro, gpt2-image, seedance, kling, the video pack (fal-ai-video-generation).
- **Voice check:** before a voice track is sent to a paid render, the voice is heard back and compared with the script (the shared Sparta voice check): a table of written / heard / fix, retakes of only the failing lines, and fixes saved to your pronunciation list for next time. Uses your ElevenLabs key (Scribe) or your Gemini key, under $0.01 a film.
- **Install:** Members: copy the install prompt from the skill's page at guyaga.club. Or by hand: `git clone https://github.com/guyaga/happy-wan ~/.claude/skills/happy-wan`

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

---

Made by Guy Aga for **Sparta by Guyaga**, the Hebrew-first AI club at https://guyaga.club. Members get the step-by-step video for this skill, the courses, hourly AI news and the community.
