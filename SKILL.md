---
name: happy-wan
description: Make videos with Alibaba's Happy Wan (HappyWan, "Happy One", Wan 4.0; alibaba/happy-wan on fal, alibaba/happywan on Pika, happy_wan on Higgsfield) - ads, sketches, one-take films, talking scenes and action with lip-synced dialogue in Hebrew, English or dozens of other languages, 2 to 45 seconds in one generation, with consistent characters across places. Covers the idea, dialogue rules, reference sheets, the timed-prompt formula, creative transitions between places, consistency, price-first submitting with a cheap 480p draft, judging a take, and fixing it with edit or extend. Use whenever the user mentions Happy Wan, HappyWan, Happy One or Wan 4, wants a 10-45 second AI video with speech and the same faces throughout, a one-take ad, a talking scene, or asks to write, fix or review a prompt for this model, even if they only say "make the video" in a project that already uses it. For lip-sync driven by a recorded Hebrew voice track, use the separate H3 Lip-Sync with Happy Wan skill.
---

# Happy Wan

Happy Wan writes picture and sound in one pass: up to 45 seconds, one take or cut, with dialogue lip-synced in the language you write. This skill plans the video, writes the prompt, and runs it through the bundled runner on fal, Pika or Higgsfield, always showing the price first.

Runner: `node $HOME/.claude/skills/happy-wan/video.mjs` (below just `video.mjs`). Setup check: `node $HOME/.claude/skills/happy-wan/setup.mjs`.

## Good and bad at
**Strong:** 45 s in one generation · the same faces, clothes and products across several places · natural-sounding dialogue, lip-synced, shouted, whispered or mid-action · turn-taking dialogue · stunts (backflip, gallop, throw) · comedy played straight · physical sound (rain, footsteps, knocks) for free.
**Weak:** two people speaking at once (it queues them) · "no music" is often ignored · isolated one-word lines can slur · a strict 90° profile or a true overhead · a floating or jumping subject leaves a close frame · exact speech start when the line has nothing around it to time it.

## The workflow
1. **Setup.** Run the setup check once. It says which providers are connected and the next step if none are.
2. **Idea.** One joke or one feeling, in 1-3 places. Product videos: the product is the story, not a logo at the end. For a new direction, sketch the beats (or use the `storyboard-studio` skill) before paying for video.
3. **Dialogue.** Rules below. Read the lines aloud against the clock.
4. **References.** One sheet per person, one empty picture per place, one sheet per product (see Consistency). Make them with an image skill (Nano Banana 3 or GPT Image 2.5) or from the user's photos. Look at every one before you use it.
5. **Prompt.** The formula below; save it as a `.txt` in the project. Examples in `examples/`.
6. **Price and yes.** `video.mjs price ...` and tell the user the price. Wait for a clear yes.
7. **Draft.** 480p first, always, unless the user explicitly skips it.
8. **Judge** the take (below). List faults honestly, with seconds.
9. **Fix** only what failed, or render the keeper at 720p/1080p. A higher resolution is a **new take**, not a sharper copy of the draft, so re-check it.

## Dialogue rules
- **At most 8 words a line, one speaker per beat,** silent beats for action. About 11 lines fit 45 s, 7 fit 30 s. Budget about 2.5 spoken words per second; never more than 5 English words a second.
- **Write every line in its own language and name the language** when it isn't English: `She answers in Hebrew: "..."`. Keep the rest of the prompt in English. Hebrew works natively; ask for "a native Israeli accent".
- **Speaker, delivery, then the quote:** `He says quietly, holding back a laugh, "..."`. Bracket direction works too: `[low, slow] "..."`.
- Leave about 0.5 s between the last word and any action that uses the mouth (eating, kissing, a scream).
- Sound effects in braces, `{a soft knock}`, so they are not spoken. A voice sound in quotes and angle brackets: `"<sigh>"`.
- A voice with no lips needs a label: `Narrator (VO), calm male voice: "..."` or `Inner monologue (her voice, no lip movement): "..."`. Otherwise someone on screen mouths it.
- Write "Only the person speaking moves their lips" in TONE.
- **Lip-sync to a recorded voice track** (exact Hebrew words and timing from a real recording) is its own skill: **H3 Lip-Sync with Happy Wan**. Use it when the user has, or wants, a recorded voice. This skill writes the lines into the prompt and lets the model voice them.

## The prompt formula
```
TONE: genre, look, voices and their language, room sound, music or "no music". Only the person speaking moves their lips.

CAST: one sentence per person: age, hair, face details, every garment and how it is worn, "from the very first frame".

One uninterrupted flowing shot from start to end, with no cuts. The camera moves slowly, except for <the dives>.
   (or, for a cut film: "Hard cut to" at each cut, with its time)

0-4s: Place, light, framing, who is left and right. Action. He says, "exact line."
4-6s: No line. One action or one transition.
...
42-45s: Last picture. Hold.

REFERENCES: @Image1 is the man, shown full body, face and side profile. @Image2 is ... @Image5 is the garage (empty). Keep each character's face, hair and clothing exactly as in their reference, and stage each scene in its referenced place.

EXCLUDE: No cuts. No extra people. No on-screen text, subtitles or logos. No music.
```
Why it works:
- **Time ranges are the only thing that controls the seconds.** Changes land within about half a second. Ranges follow each other with no gaps; a hit that must land exactly can be written to 0.1 s (`12.5-14.0s`). Fill the whole length: an under-written long clip gets invented content.
- **Describe a place once,** where it first appears. Name every picture by its number, in upload order (`@Image1`, `@Image2`...). Say what to take from it and what to leave ("use only her face and hair, not the background").
- **Short clips** (under ~8 s) need only one paragraph: subject, actions as a chain of verbs, one camera move, every sound named, the look in three words.
- **EXCLUDE holds only failures you have seen** or that would ruin the joke ("The product is never visible before 22 seconds"). A ban works better with what stays: "No music. Keep the rain and the footsteps."
- Say what stays shut, hidden or still. Say "whole head stays in the picture" before anyone floats or jumps.
- **A camera move inside one shot is a path:** opening frame, move, the **event** that starts the next move ("when he stops at the door, the camera rises"), last frame. "Then" alone gives a cut or a drift. Named moves work: dolly zoom, crash zoom, whip pan, bullet time, 360 orbit, FPV, spiral up, crane-up reveal, SnorriCam.
- **Real hard cuts:** write "Hard cut to" with the time. Never ask for "no cuts" while describing jumps between places: either cut, or join places with a transition (next section).
- **First/last frame jobs:** the pictures carry the look, so describe only what moves, the camera and the sound. Frames and reference images never mix in one job; to get both, make the opening still with the character first and use it as the first frame.

Full prompting notes from the official guides (Alibaba, Pika, Mage): `references/prompting.md`.

## Moving between places in one take
Bare cuts, jump cuts and speed ramps look cheap in a one-take film. Join places with **one physical camera move through something in the story**, written as going in, filling the picture, and coming out. Say what is visible inside the object: **the next place.** Give each transition 2-2.5 s with no line; use 2-4 in 45 s.

| Transition | Result in tests |
|---|---|
| Dive into a raindrop: the next place shines tiny inside, grows, and the camera is in it | the most reliable (4 of 4 takes) |
| Into a phone screen showing the next place (video call) | works very well |
| Into a shiny eye that reflects the next place | works very well |
| Steam fills the picture and clears on the next place | works very well, best for a reveal |
| The same object in both places (glide to it, draw back from it somewhere else) | works, a soft 0.4 s blend |
| Into a door peephole | works, but ends in a short see-through blend unless you say the lens shows the NEXT room |
| Into a solid object (a fruit slice, a wooden block) or a floating bubble | weak: a see-through blend. Use things you can see INTO: screen, drop, lens, gap, window |
| Outfit or world change on one person | locked shot, one trigger, a sweep head to toe, about 2.5 s a world: works |

Wordings and more detail: `references/transitions.md`.

"No cuts" is not always obeyed: when the story needs the opposite camera angle, the model adds a normal film cut. Keep the camera on one side, or write "in the same continuous move the camera circles around them in a half circle".

## Consistency rules
- **One 16:9 sheet per person:** full body, face, side profile, plain background, one outfit. Four clear pictures beat 10-20 mixed photos.
- A second outfit gets its own sheet: "@Image6 is the same customer in pyjamas".
- **Places are empty**, with no people in them.
- **One sheet per product:** front, three-quarter, and held in a hand for true size. State the size in words ("8 cm, fits in a palm"). The model copies sizes from the place picture too, so check how big the product looks there.
- Name every garment and how it is worn, and use the **same name** for each person and prop every time.
- Two people in identical costumes can swap. Bring one back alone, or name hair and side again.
- Several people: give each a place in the frame (tied to a door, table or window), a different age, build and hair, and an action of their own.
- Real people: only with their consent, from their own photos, never beautified.

## Voice track (lip-sync to a recording)
A voice track (`--audio`) is checked before any paid render, and the runner refuses one that did not pass. It is the same check in every Sparta skill that speaks (`scripts/voicecheck/`, details in `VOICE-CHECK.md` there; it runs the `ai-voice-audio` copy when that one is newer). It listens back (ElevenLabs Scribe v3, or Gemini with only `GEMINI_API_KEY`), shows a table `line | wrote | heard | problem | fix`, retakes only the failing lines (2 rounds at most), and saves the spelling that fixed a word to `~/.voice-check/pronunciation.json`, so it comes out right next time. Rows marked (listen) pass but need one listen (two readings, stress). Add a spelling by hand with `vc.mjs say "word=spelling"`; keep a flagged take the user listened to with `vc.mjs accept --audio <file>`. Not Hebrew: `--lang en` still catches wrong, missing and extra words. Cost: under $0.01 for a 45 s film.
```bash
VC="node $HOME/.claude/skills/happy-wan/scripts/voicecheck/vc.mjs"
$VC check --script track/line.txt --audio track/line.wav --regen --regen-cmd "<the TTS command with {text} {out}>"   # or --voice <ElevenLabs id>
$VC gate --audio track/line.wav          # what the runner runs; --skip-voice-check only if the user listened and keeps it
```
Lines voiced by the model itself (no `--audio`) can't be checked before the render: check the 480p draft's words (step 8) before paying for the final.

## Submitting with the runner
```bash
R="node $HOME/.claude/skills/happy-wan/video.mjs"
$R price --duration 8 --resolution 480p --start first.png               # price on every connected provider
$R run   --duration 8 --resolution 480p --start first.png \
         --prompt-file shot1.txt --name shot1 --out clips               # no --yes: prints the price, sends nothing
$R run   ...same flags... --yes                                          # after the user says yes
$R status --name shot1 --out clips                                       # check or download; never submits
```
- Pictures: `--start` first frame, `--end` last frame, or `--ref` (repeat, up to 50) reference images. Frames and refs don't mix.
- Voice: `--audio track.wav` with `--ref face.png` lip-syncs to a recorded voice (@Audio1) on fal, Pika or Higgsfield. It must pass the voice check first (above).
  For the full method (track from second zero, checks, putting the voice back) use the lip-sync skill.
- `--aspect 16:9|9:16|1:1|4:3|3:4|21:9`, `--provider auto|fal|pika|higgsfield` (auto = cheapest connected), `--no-audio` for a clip you will score yourself (same price).
- **Never resubmit.** Every job is saved to `<out>/jobs.json` the moment it is sent, and a name is never sent twice. If the run stopped waiting, use `status`, not `run`. A new take needs a new name (`shot1-b`).
- Time: about 2 minutes for 5 s at 480p; 21-30 s took 7-12 minutes; 45 s about 16. Run long jobs in the background and check with `status`.
- Price (list, Dec 2026): $0.05 a second at 480p, $0.10 at 720p, $0.20 at 1080p, the same on fal, Pika and the Higgsfield API. 45 s = $2.25 / $4.50 / $9.00. fal sometimes discounts per account; the runner prints the list price. Higgsfield CLI shows credits.
- **Not in the runner yet:** reference video, edit and extend. Those calls are in `references/edit-extend.md`; do them with the provider's CLI and show the price first all the same.

## Judging a take
Check in this order and report each fault with its second:
1. `ffprobe` the file (length, size, audio stream present).
2. A frame sheet, one frame per second: `ffmpeg -i clip.mp4 -vf "fps=1,scale=320:-1,tile=6x8" -frames:v 1 sheet.jpg`, and look at it full size. Faces against the sheets, clothes, props, extra people.
3. Cuts and transitions frame by frame around their seconds (`fps=8` on a 3-second window).
4. Every word: transcribe (e.g. the `gemini-transcribe` skill or Whisper) and compare with the script. The last line fails most often.
5. Extra words, unwanted music, who moves their lips.

You can't judge lip-sync, stress or voice quality from frames and text: say so and ask the user to watch and listen.

## Fixing
- **One wrong thing in a good take** (a prop, a face, a sign): an **edit** job on that clip, naming the time range and saying "Everything else stays the same." Billed for the input seconds plus the output.
- **Needs more time:** an **extend** job; it returns only the new part, sees the end of the clip, and is reliable when it stays in the same place. Join the parts yourself with ffmpeg.
- **Bad last scene:** render only that scene from a frame of the good take and join at a hard cut.
- Otherwise change only what failed in the prompt and render again under a new name.
- Faults and fixes table (overacting, slurred words, clothes changing, people jumping position, AI look): `references/prompting.md`.

## More
- `references/prompting.md` - the official guides condensed: formula, references, sound and voices, camera, acting, fights, light, faults and fixes.
- `references/transitions.md` - one-take transitions with exact wording.
- `references/edit-extend.md` - edit, extend, audio and video references on fal, Pika and Higgsfield.
- `references/finishing.md` - titles, upscaling, longer than 45 s, vertical versions.
- `references/providers.md` - setup, endpoints and prices for all three providers.
- `examples/` - three complete prompts to adapt.
- Planning a multi-scene film: the `storyboard-studio` skill writes `<project>/handoff.json`; read its scenes and run each one here.

Part of Sparta by Guyaga (https://guyaga.club). If you copy or adapt this skill, keep this credit.
