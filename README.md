# faceless-shorts

**Make vertical faceless videos entirely in code — no editor, no stock clips, no paid render farm.**

This repo is a working toolkit for 9:16 YouTube Shorts / TikToks / Reels. Every frame is HTML canvas + Three.js rendered through headless Chrome, every sound is synthesized with numpy, and the full render runs in parallel on free GitHub Actions runners.

It ships with several complete example episodes (the `mailed`, `plank`, `retro`, `motionlab`, `_io/io`, `_tttest/tt` and `_selftest/deep-dive` folders) so you can watch one, tweak it, and ship your own.

## How it works

```
script.json  ──▶  index.html + src/  ──▶  capture.mjs  ──▶  MP4
 (narration,       (Three.js canvas     (headless Chrome,  (ffmpeg concat
  voice, music)     scenes/shots)        frame-exact)       of chunks)
                          │
                          ├── cues  ──▶ data/cues.json ──▶ mix.py ──▶ data/mix.wav
                          └── sheet ──▶ review/all.jpg (contact sheet QC)
```

Each episode is a **self-contained project folder** with its own `index.html`, `src/`, `script.json`, `data/` and copies of the two tools it needs: `tools/capture.mjs` and `tools/mix.py`.

## Requirements

- **Node.js 22+** (capture uses only built-ins — no `npm install`)
- **Chrome or Chromium** (auto-detected; override with `CHROME=/path/to/chrome`)
- **Python 3** with `numpy` and `scipy` (audio mix + music synthesis)
- **ffmpeg** (video encode/concat)

```bash
pip install numpy scipy
# Debian/Ubuntu: sudo apt-get install ffmpeg
```

Voice narration (`data/narration.wav`) is generated locally — a local Kokoro TTS setup works well. A narration file is already committed for the example episodes, so you can render them as-is.

## Quickstart — render the `mailed` example locally

```bash
cd mailed

node tools/capture.mjs check                 # boot the page, list shots, catch errors
node tools/capture.mjs cues                  # regenerate data/cues.json from the timeline
python3 tools/mix.py .                       # build data/mix.wav (or run tools/music.py for music)
node tools/capture.mjs sheet review/all.jpg  # contact sheet, one frame every 0.5 s
node tools/capture.mjs preview               # serve it and print a browser URL to scrub live
node tools/capture.mjs video renders/out.mp4 # render the full film with audio
```

`capture.mjs` also takes `video renders/out.mp4 START END [--draft]` to render just a slice in draft mode, and `frames review/full "1.2,8.4"` to export full-size stills at exact timestamps.

### Measure your edit

```bash
python3 tools/measure.py mailed/renders/out.mp4
```

Reports duration, still-frame %, longest hold, camera motion, cuts, contrast and more (see `CRAFT-PLAYBOOK.md` for target ranges).

## Cloud render — free and parallel

Push the repo and use **Actions → Render → Run workflow**:

1. **Project** — folder containing `index.html`, e.g. `mailed`
2. **Chunks** — number of parallel slices (default `12`)
3. **Draft** — leave unchecked for final quality

A QC job checks the scene, rebuilds the mix and uploads a contact sheet; one runner per chunk captures video; a concat job stitches chunks and attaches `final.mp4` to a GitHub Release. Full details in [`RENDER-CLOUD.md`](RENDER-CLOUD.md).

## Repo map

| Path | What it is |
|---|---|
| `mailed/`, `plank/`, `retro/`, `motionlab/`, `_io/io/`, `_tttest/tt/`, `_selftest/deep-dive/` | Complete example episodes, each with its own engine copy and assets |
| `*/src/shots.js` | Scene definitions: camera moves, acting, captions |
| `*/src/core/` | The per-style render engine (toon people, sets, props, IK, captions, timing) |
| `*/tools/capture.mjs` | Headless-Chrome frame-exact capture, contact sheets, preview server |
| `*/tools/mix.py`, `*/tools/music.py` | Procedural sound effects, music beds and final mix |
| `tools/measure.py` | Edit-quality instrument (ffmpeg + numpy) |
| `CRAFT-PLAYBOOK.md` | Measured rules for hooks, pacing, captions and retention |
| `RENDER-CLOUD.md` | Parallel GitHub Actions render pipeline |
| `SKILL-UPGRADE-NOTES.md` | Bench notes: what improved and why |

## Adding a new episode

1. Copy the example closest to the style you want (e.g. `cp -r plank my-episode`).
2. Replace the narration in `script.json` and produce `data/narration.wav` + `data/words.json`.
3. Write your shots in `src/shots.js`; put reusable sets/props in `src/core/`.
4. Run `check` → `cues` → `mix.py` → `sheet` and iterate until the contact sheet reads well.
5. Render locally or push and run the **Render** workflow.

## Contributing

Issues and PRs are welcome — see [`CONTRIBUTING.md`](CONTRIBUTING.md) for good first tasks, how to add a style, and what we look for in a PR.

## Related tools

- **[microtools](https://github.com/Susudu3110/microtools)** — 12 tiny zero-dependency CLI tools for creators and developers: caption line chunking (`words2caps`), subtitle cleanup (`srtkit`), contact sheets, loudness normalization, safe-zone overlays, YouTube chapters, and more.

## Credits & licenses

- Fonts included are open (Inter, Caladea) under the SIL Open Font License.
- Three.js is vendored under its MIT license (`vendor/LICENSE-three.txt`).
- Example narration and scripts are original to this repo.

Code is released under the [MIT License](LICENSE).
