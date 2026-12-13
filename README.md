# How You Invented: make "How you invented the ___" Shorts with Claude Code

A free skill folder. Open it in Claude Code, name an object, and Claude makes the whole Short on your computer:
the script, a 3D scene with real-looking people in a real place, every shot cut on the voice, captions and real
recorded sound effects. The one thing that is yours is the voice.

## Download
**[how-you-invented.zip](https://github.com/tenaxtime/how-you-invented/releases/latest/download/how-you-invented.zip)** (about 134 MB, from the latest release). The zip holds the whole folder, 3D people and textures included, so they stay out of git.

## Use it
1. Unzip `how-you-invented.zip` anywhere.
2. Open the `how-you-invented` folder in Claude Code (desktop app: open the folder; terminal: `cd how-you-invented`, then `claude`).
3. Type: **make a how you invented Short about** and your object, for example `make a how you invented Short about the mailbox`.

Claude then, in order:
1. reads `objects.md` (the objects already taken, and the ones still open),
2. searches YouTube for "how you invented the <object>" so you don't copy one that's taken,
3. writes `shorts/<object>/script.txt` on the ladder every hit uses,
4. runs `check_script.py` on it,
5. writes `vo.txt`, the text for your voice,
6. builds the scene in 3D with three.js,
7. cuts every shot on the voice,
8. checks every frame,
9. lays the sound effects, and renders the 9:16 MP4.

**Your voice:** read `shorts/<object>/vo.txt` (yourself, or with a natural AI voice like ElevenLabs; a robotic built-in voice makes the Short sound cheap) and save it as
`shorts/<object>/voice.wav` (or .mp3 / .m4a). Leave a short pause between lines. Claude puts every cut on your read.
Until then you get a rough cut with sound effects and no voice.

## What you need
Claude Code, Python 3.9+, Node 18+ and ffmpeg. The first thing Claude runs is a setup check
(`python3 scripts/doctor.py`) that tells you exactly what to install if anything is missing, worked out for your own
computer (a Homebrew Python, for example, needs a virtual environment first, and the doctor says so). On a Mac,
ffmpeg is easiest with Homebrew (brew.sh, then `brew install ffmpeg`). Optional: `yt-dlp` for the YouTube check
(`brew install yt-dlp`, or `python3 -m pip install yt-dlp`). Rendering needs Google Chrome, or the engine's own
Chromium: `cd engine && npx --no-install playwright-core install chromium`.
Tested on a Mac with Apple Silicon. The scripts are written to run on Windows and Linux too, but only the Mac was tested.

Rendering takes a while: about 0.6 s a frame on an M-series Mac, so 10-15 minutes for a 37-second Short. Claude
runs renders in the background.

## Examples inside
`shorts/garage-door/` and `shorts/hammock/` are two finished scripts with their word clocks; their 3D scenes are
`engine/garage.*` and `engine/hammock.*`. Claude copies the hammock as the template for a new object.

## Other AIs
It's a plain folder of instructions and scripts, so other AI agents that can run code on your computer should be able
to follow `SKILL.md` too (`AGENTS.md` points them to it). Only Claude Code was tested.

Free to use and change for your own videos, monetised or not; not for resale. Full terms: `LICENSE`.
Credits and licences for the 3D people, textures and models: `CREDITS.md`.
