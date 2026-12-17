# HANDOFF

Everything needed to continue this work in a different agent.

## State
- Repo: https://github.com/faidahqtz-hub/cinematic-motion-graphics (public, `main`)
- Engine, skill, fonts, docs, 3 hero images and a rendered 10s demo are all committed and pushed.
- Nothing is uncommitted locally.

## Run it
```bash
pip install pillow numpy "rembg[cpu]" onnxruntime
export FFMPEG_BIN=/path/to/ffmpeg
python engine/motionfx.py examples/spec_altraware.json out.mp4
```
First run downloads the rembg u2net model (~170MB) once and caches
`<hero>.cutout.png`. ~2.5 min per 10s 1080p reel on CPU.

## Read in this order
1. `SKILL.md` - the agent-facing contract (setup, spec, effects, troubleshooting)
2. `docs/HOW_THIS_WAS_BUILT.md` - full walkthrough incl. bugs found and fixed
3. `docs/GITHUB_REFERENCES.md` - research survey + upgrade paths
4. `docs/UNIVERSAL_TEXT_TO_BEATS_PROMPT.md` - turns any text/script into
   per-beat 10s generation prompts while holding one locked style system

## Known open items (not started)
- Audio: music bed + whoosh on scene cuts (ffmpeg `-i music.mp3 -shortest`)
- True depth: MiDaS/ZoeDepth per-pixel parallax instead of 2 cutout layers
- Swahili translation of SKILL.md / README
- Batch mode: one script, N reels from N topics
- Duplicate copy still sits in the `faida-content` repo until removed

## Gotchas learned the hard way
- Never write two ffmpeg outputs to the same path concurrently - it corrupts the
  mux silently (file decodes then fails past a few seconds).
- ffmpeg with `-movflags +faststart` rewrites the file on finalise; wait for the
  process to exit before compressing, or you read a half-written file.
- Long headlines clip: the engine auto-shrinks to the safe width, but also lower
  `bold_size` if a word is very long.
- Gold/accent text on a light hero needs `text_stroke`; the top gradient alone is
  sometimes not enough.
