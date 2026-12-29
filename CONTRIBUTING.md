# Contributing to faceless-shorts

Thanks for taking a look! This is a code-first video toolkit, and there are plenty of self-contained ways to help.

## Good first contributions

- **New style / example episode** — copy the closest existing project folder and swap in your own scenes and narration.
- **New shot or transition type** — add a reusable scene primitive to a `src/core/` engine and wire it into `shots.js`.
- **New procedural sound or music preset** — extend `tools/mix.py` (cue types) or `tools/music.py` (music presets).
- **Cross-platform fixes** — `capture.mjs` looks for Chrome in several locations; Windows and Linux path handling can always use more real-world testing.
- **Docs** — troubleshooting notes, a short "my first episode" walkthrough, or clarifications in `RENDER-CLOUD.md`.
- **Measurement ideas** — new diagnostics in `tools/measure.py` that help catch dead frames or broken contrast.

If you want to work on something larger, open an issue first so we can agree on the shape.

## Development setup

```bash
git clone https://github.com/<you>/faceless-shorts.git
cd faceless-shorts
pip install numpy scipy
# Chrome/Chromium and ffmpeg required, see README
```

Verify a render still works before opening a PR:

```bash
cd mailed
node tools/capture.mjs check
node tools/capture.mjs cues
python3 tools/mix.py .
node tools/capture.mjs sheet review/all.jpg
```

## Pull request expectations

- Keep each PR focused on one change.
- If you touch an engine copy inside an episode, test that episode with `capture.mjs check` and `sheet`.
- Include a contact sheet or a short explanation in the PR description for visual changes.
- Don't commit `renders/`, `review/`, `data/mix.wav` or large media (they're gitignored).
- Avoid adding npm or pip dependencies unless clearly necessary; the toolkit aims to stay lean.

## Reporting bugs

Open an issue with:
- what you ran (exact command),
- what happened vs. what you expected,
- OS, Node version, Chrome version.

## Licensing

By contributing you agree that your contributions are licensed under the MIT License (see `LICENSE`).
