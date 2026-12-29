# Edit, extend, audio and video references

The bundled runner (`video.mjs`) sends text, first/last frames and reference **images**. It does not yet send reference audio or video, or edit and extend jobs. Run those directly with the calls below. The rules still apply: **price first, the user's yes, one submit, save the request id, never resubmit to check a job.**

Checked 29 December 2026.

## Prices
Edit and extend bill the **input video seconds plus the output seconds**, at the same rate: $0.05 / $0.10 / $0.20 a second at 480p / 720p / 1080p. Example: extending a 10 s clip by 5 s at 480p = (10 + 5) x 0.05 = $0.75. Tell the user before sending.

## Prompting
- **Edit:** your clip is Video 1. Say where (a time range, a shot number, or an event: "when the man stands up"), point at the thing precisely ("the person in the green T-shirt on the left"), describe only the change, and always say what stays: "Keep the actions, the dialogue and everything else the same." The output keeps the clip's length.
  - Add an effect: time, style, detail, where it sits, what it touches, how it enters and leaves.
  - Change the camera: "0-2 s: change the camera movement to a dolly-in with counter-zoom."
  - Change the words or music: "Replace his line at 3-5 s with: '...'. Keep his voice."
- **Extend:** "Extend @Video1 forward: ..." (or backward, or "in both directions: 3 s backward and 5 s forward"). Describe only the new footage, starting from the clip's last moment. Forward or backward returns only the new part; both directions returns the whole clip. Join parts yourself with ffmpeg.
  - Reliable when it stays in the same place with the same people. Moving to a new place inside an extension often invents the place or recasts people; attach a reference clip or picture of the new place, or prefer a separate generation joined through a transition (`transitions.md`).
- **Bridge:** "Bridge the gap between @Video1 and @Video2" (up to 10 clips; the whole result is billed).
- **Reference video for motion/camera only:** "Use @Video1 for the camera movement only, not its people, place or sound."

## fal
Upload local files first: `genmedia upload <file> --json` gives a URL (or upload with the fal API as in `providers.md`).

| Job | Endpoint | Fields |
|---|---|---|
| Reference images + audio + video | `alibaba/happy-wan/reference-to-video` | `prompt`, `reference_image_urls` (50), `reference_audio_urls` (10, wav/mp3, 2-45 s each, 45 s total, 15 MB each), `reference_video_urls` (45 s total), `duration` 2-45, `resolution`, `aspect_ratio`, `audio` |
| Edit | `alibaba/happy-wan/edit-video` | `prompt`, `video_url` (= Video 1), optional `reference_image_urls`, `reference_video_urls` (Video 2...), `reference_audio_urls`, `resolution` (**default 1080p: set 480p for drafts**), `audio` |
| Extend | `alibaba/happy-wan/extend-video` | `prompt`, `video_url`, optional `reference_video_urls`, `duration` 2-45 (default 5), `resolution` (**default 1080p**), `audio` |

With genmedia (array values as a JSON string):
```bash
genmedia run alibaba/happy-wan/edit-video --async --json \
  --prompt "From 4s to 6s, the cup in her hand becomes a red cup. Everything else stays the same." \
  --video_url "<uploaded url>" --resolution 480p
# returns request_id: save it, then only ever:
genmedia status alibaba/happy-wan/edit-video <request_id> --result --download
```

## Pika
Base `https://api.dev.pika.art`, header `X-API-Key: $PIKA_API_KEY`, plus an `Idempotency-Key` header on the submit (reuse the same key if you must retry a failed network call: Pika then returns the same job instead of a new one).

| Job | Path | Fields |
|---|---|---|
| References | `POST /v1/media/alibaba/happywan/reference-to-video` | `prompt`, `reference_image_urls`, `reference_audio_urls`, `reference_video_urls`, `duration`, `resolution`, `ratio`, `audio` |
| Edit | `POST /v1/media/alibaba/happywan/video-to-video` | `prompt`, `video_url` (MP4/MOV 2-45 s, 100 MB), `reference_video_urls`, `reference_image_urls`, `reference_audio_urls`, `resolution`, `audio` |
| Extend | `POST /v1/media/alibaba/happywan/video-extension` | the same plus `duration` (2-45 or `"auto"`) |

Free quote before sending: `POST https://api.dev.pika.art/catalog/apis/alibaba%2Fhappywan%2Fvideo-to-video/quote` with the same body. Poll `GET /v1/media/jobs/{id}`. `happywan-prime` paths exist for 4K.

## Higgsfield
Models `happy_wan` / `happy_wan_prime`. In the CLI: `higgsfield model get happy_wan` lists the flags; edit and extend are a mode (`video_edit`, `video_extend`) with exactly one input video for edit, and the first video continued for extend. Get the cost with `higgsfield generate cost ...` first. API paths: `alibaba/happy-wan/video-edit` and `alibaba/happy-wan/video-extend`.
