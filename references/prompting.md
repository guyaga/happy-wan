# Prompting Happy Wan

Condensed from the official and partner guides, read December 2026, plus tested notes:
- Alibaba Model Studio, HappyWan prompt guide: https://www.alibabacloud.com/help/en/model-studio/happywan-video-generation-prompt-guide
- Pika, HappyWan: Prompt Guide: https://pika.art/learn/happywan-prompt-guide
- Mage, How to prompt HappyWan (Wan 4.0): https://www.mage.space/models/happywan/prompting-guide

## What it is
- Alibaba's model (also sold as Wan 4.0). 2-45 seconds in one pass, 480p, 720p or 1080p (`happy_wan_prime` on Higgsfield adds 4K/HDR).
- Writes the soundtrack in the same pass: dialogue in dozens of languages including Hebrew, lip-synced, plus effects and music.
- Three modes, chosen by what you attach: **text only**, **frames** (first, last or both), or **references** (up to 50 images, 10 video clips totalling 45 s, 10 audio files totalling 45 s). Frames and references never mix in one clip.
- Also edits a clip, extends it forward or backward, and bridges up to 10 clips (`edit-extend.md`).
- No seed: the same prompt gives a new take each time. Keep the takes you like.
- Prompt limit: 25,000 characters.

## Two formulas (Alibaba)
**Basic:** Subject + Scene + Action or event + References.
`The orange cat in @Image1 chases falling ginkgo leaves across a rooftop in the afternoon. Clouds drift in the distance.`

**Advanced (sequences, several references):** Overview + Reference mapping + Overall setup + Shots.
- Overview: video type, central event, tone, in one sentence.
- Reference mapping: what each asset is, what to take, where it applies, what to leave.
- Overall setup: scene (place, time, weather, layout) + subjects (identity, look, wardrobe, props, voice) + aesthetics (light, colour, texture) + global rules.
- Shots: per shot or time range, subject + action + camera + sound.

**Pika's version:** Story + Beats (action and camera) + Look + Sound + Rules, with reference roles first.
```
@Image1 is [character: face, hair, outfit]. @Image2 is [the place]. @Video1 sets [the moves / the camera / the cut timing] only.

A [length]-second [kind of film]: [one-sentence story].

0-4s: [shot size and camera move]. [One main action.] [How the beat ends.]
4-9s: [next shot]. [Action.] [Ending.]

Look: [style, light, colour, texture].
Sound: Woman (Hebrew, warm, quick): "..." [ambience] [effects] [music, or "no music"].
Rules: [what stays the same]. [what must not appear].
```

**Mage's short-clip template:** `[Subject] [does what, in order] in [where]. Camera: [shot size and one move]. Sound: [...]. [Style, colour, mood].` Lead each beat with a verb.

## Timing
- **Time ranges control the seconds.** Changes land within about half a second of the numbers (a test asked for cuts at 9, 15, 22, 30, 40 s and got 8.8, 14.7, 21.8, 29.7, 39.8). Numbered beats without times drift.
- Ranges connect with no gaps. Tenths for a hit that must land: `00:00.0-00:03.1`.
- Too little content leaves room to improvise; too much compresses actions, speeds up speech or drops lines.
- Long take: 5-10 s per beat. Cut sequence: 2-5 s per shot. A close-up can be 1 s; a group, a big place or a spoken line needs more.
- One unbroken shot: say so in the first line, "Generate single shot. One continuous take with no cuts.", and give the camera a path with a start, waypoints and an end.
- Restate a person's look in later beats of a long clip, and pin outfits "from the very first frame".

## References: one job each, say what to take and what to leave
Numbered per type in upload order: `@Image1`, `@Video1`, `@Audio1` ("Image 1" also works). Recount when a reference does the wrong job.

| You want | Write |
|---|---|
| A first frame from a picture | "Use @Image1 as the first frame." (frames mode) |
| The face only | "Use @Image1 for her face and hairstyle. Keep the mole under her left eye; do not use its clothing or background." |
| A place without its people | "Use @Image2 for the alley's layout and texture, without the pedestrians." |
| Motion, camera or cut rhythm | "Match the camera movement in @Video2" · "Match the editing rhythm and cuts in @Video1" · "For Shot 2, use the camera move from 2-5 s of @Video1, with a coffee cup as the subject." |
| An action only | "Use @Video1 for the umbrella-passing action, not its people, place or sound." |
| An effect | "Give the character in @Image1 the flame effect shown in @Video1." |
| Colours or light only | "Reference only the colours and lighting of @Image2, not its people." |
| A voice colour only | "Use @Audio1 for her speaking voice. Do not use its words, music or other sounds." |
| Material or lettering | "Match the jacket's fabric to @Image1" · "Match the title font in @Image1" |
| Exact keyframes | "Match the shot grid in @Image1, locking the keyframes at pixel level." A grid is followed panel by panel; a storyboard is looser. |
| Keyframes in order | "Use @Image1-@Image7 as keyframes." |
| Blocking from a plain 3D sketch | "Match the blocking in @Image1: the white figure is the man, the yellow figure is the woman." |
| Join clips | "Bridge the gap between @Video1 and @Video2." |

- Never describe something that contradicts the picture. You don't need to repeat what the picture already shows clearly.
- One reference of an object loses details; 5-40 object references were all found in tests.
- Several pictures of one person: say they show one person and that only one of them appears.
- A product page image up to 8:1 tall, a manual or a poster can be turned into a video directly.

## Sound
- Every line: speaker, speaking verb, delivery, then the words in quotes in their own language, with the language named. Keep the rest in English.
- `"words"` is speech, `{a soft knock}` is a sound effect, `"<sigh>"` is a voice sound. On-screen text also takes quotes, so write "subtitles at the bottom:" or "no subtitles".
- Density: about 2.5 words a second is comfortable; at most 5 English words (10 Chinese characters) a second. Leave silent beats: "4-6 s: silence. {a cup set down on the table} Their eyes meet."
- Lead with emotion and action before the line: "Out of breath, she speaks in broken gasps: '...'"
- An open soundtrack gets filled: write "No dialogue." and "No music." when you want them gone ("no music" is still sometimes ignored). Better: "No music. Keep the rain and the footsteps."
- One short sound: "a single...". Constant: "continuous, throughout the clip". Distance: "far away", "echo in an empty hall", "from off-screen right". Sound can lead a cut: "a knock first, then the camera moves to the door."
- "Clear dialogue, music quieter than the voices."
- Describe each voice once: gender, age, colour (deep, raspy, bright, breathy), language, accent. "Not an announcer's voice" helps.
- Several languages in one clip work: name the language of each line, give each speaker their own close-up.
- Animals, toys and robots speak if given a fitting voice.
- Music to order: mood, genre, instruments, tempo, how it develops. In parts: one line per range, "style changes land at 15 s and 33 s". One piece: "one continuous track from the first second to the end; do not split it by shot".
- Singing: who sings (on screen with lips, or background), voice, style, language, lyrics in quotes.
- A supplied audio file can be: voice colour only, the words and delivery ("replicate his lines and delivery from @Audio1"), the track itself from zero ("@Audio1 is placed at zero and drives the lips at its original speed"), a sound at a moment ("use the sound from @Audio2 at 5-6 s"), or music for the whole clip (same length as the video). In tests an uploaded dialogue read was re-voiced and its pauses were not kept reliably; for exact Hebrew lip-sync to a recording use the H3 Lip-Sync with Happy Wan skill.

## Camera
- One shot: opening frame, move (direction, speed, size, shake), last frame. Name what is circled or followed.
- Several moves in one shot: in order, joined by a visible event, not "then". Two at once: "while pushing in, it pans right".
- Plain words work ("the camera slowly pushes in"). Named moves: push in / pull out, orbit, tracking shot, whip pan, crash zoom, crane up and back, dolly zoom, bullet time, 360 orbit, hero shot from below, FPV drone, spiral up, SnorriCam, handheld follow, camera static.
- Physical detail sells realism: spray, dust, steam, fabric in the wind, reflections, light from sources in the scene.

## Acting
Setting, who they are to each other, what each wants, then the line or event that triggers the change. One or two visible signs, not five: where the eyes go, the mouth, the hands, a breath. Finish with the style: "natural and restrained". Order with "first", "then", "after a beat". "Slightly", "slowly", "a brief pause" keep it from going over the top.

## Fights and action
Who fights whom and why, the place and things in it, how it ends. Summarise ordinary exchanges ("a few quick blows at close range") and spell out only one or two key moves: move, direction, speed, target, and the reaction of body, prop and surroundings. Say where a blow lands and what kicks up. Writing every step makes it stiff.

## Look
- Name the style first, then one or two visible details. If unsure, start from the mood. Never stack "photorealistic" on an animated style.
- Light: source, side, what it hits. "Overcast daylight from the window on the left, soft shade on the other cheek."
- Skin: one or two details at most. "Pores", "oily", "extremely sharp" get exaggerated.
- Logos and lettering creep onto boats, cars, signs: "with no name or markings" on the object, and "No text, names, emblems or logos anywhere in frame." at the end.

## Frames mode
- The frames carry the subject, place and style: describe only what moves, the camera and the sound. Describing the frame again adds noise.
- First frame only: the clip opens there. Last frame only: describe what leads up to it. Both: describe the path between them.
- The clip takes the shape of the frames, not the aspect setting.
- Longer stories: save the last frame of each clip as the first frame of the next. A loop: the same picture as first and last frame.
- Frames + a character from a reference is refused: make the opening still with the character first.

## Faults and fixes (official table plus tests)
| Fault | Fix |
|---|---|
| Overacting, red nose or eyes when crying | "Sad yet restrained, eyes glistening, no tears falling"; "the nose keeps its natural colour" |
| Slurred, rushed or missing words | Fewer words or a longer clip; "unhurried pace, brief pauses, delivering the full line clearly" |
| Clothes or props change | Same name every time; "wears the red scarf throughout and never takes it off"; "the cup stays in the right hand" |
| People jump positions | Tie them to fixed things (door, table, window), say who faces whom, write every turn or step that changes it |
| Two people merge or swap outfits | Each named every time, own outfit "from the very first frame", own place and action |
| Copies too much from a picture | Say what to leave out |
| Everyone in a group looks alike | Different age, build, hair and colour for each |
| Choppy action | Fewer moves; say how one leads into the next |
| Unwanted cuts in a one-take | "Generate single shot. One continuous take with no cuts." as the first lines; keep the camera on one side |
| Looks like AI | Check the reference first; plain diffused light, matte skin, fewer quality words |

## Official helper skills
Alibaba publishes `happywan-pe-en` (prompt writer) and `happywan-clay-render-en` (plain 3D blocking previews through Blender). Not bundled; read their code before installing.

## Cheap first
Block at 480p, then render the keeper at 720p/1080p. A higher resolution is a new take, not a sharper copy.
