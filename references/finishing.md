# Finishing

## Titles
Don't ask the video model for text: it misspells and adds logos. Add titles afterwards over the last shot, or hide them behind a wipe that belongs to the story (foam, steam), with any motion-graphics tool (HyperFrames, Remotion, After Effects, CapCut). Avoid a black slide with text.

## Sharper and smoother
Only after the user approves a take. Two routes:
- Render the same prompt again at 720p or 1080p. It is a new take, not an upscale of the draft: check it again.
- Upscale the approved file with a video upscaler (Topaz Video, or an upscaler model on fal), and add frame interpolation for 60 fps if wanted. Do the sound fixes first and copy the sound across untouched.

## Pacing
Get the pace in the generation (time ranges in the prompt). Fixing it later with jump cuts or speed ramps looks cheap.

## Longer than 45 seconds
- Extend sees only the end of the clip, returns only the new part, and is reliable when it stays in the same place (`edit-extend.md`).
- For a new place, prefer a separate generation and join the two through an object both share (`transitions.md`), or use the last frame of part 1 as the first frame of part 2.

## Vertical versions
A vertical version needs its own generation at 9:16, with the people sheets still 16:9 and the place pictures made vertical. Don't crop a wide take.

## Checking the file
```bash
ffprobe -v error -show_entries format=duration:stream=codec_type,width,height,r_frame_rate -of compact clip.mp4
ffmpeg -y -v error -i clip.mp4 -vf "fps=1,scale=320:-1,tile=6x8" -frames:v 1 sheet.jpg
```
