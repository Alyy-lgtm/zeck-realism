# Zeck Realism — every technique from the videos, for Claude Code

A repo that collects **everything the realism videos teach**, plus the Zeck
skills, so Claude Code can make a Zeck-style 3D video that is **perfectly
realistic** — by using every single technique, not just the easy ones.

## The idea

"Make it look real" changes almost nothing, because it doesn't say what is
missing. The videos in this repo name exactly what is missing — one technique
at a time, each one a switch you turn on. This repo gathers all of them in one
place, with the instruction that Claude must use **all** of them.

## What's in here

| Folder / file | What it is |
|---|---|
| `CLAUDE.md` | **Read first.** The master instruction: use EVERY technique, no skipping. |
| `techniques/ALL-TECHNIQUES.md` | The consolidated master list — every technique, resource, and tool, with which video teaches it. |
| `techniques/desert-race-nitro.md` | The desert race (Mad Max) — 12 words. "Same race, twelve words later." |
| `techniques/snow-rally.md` | The snow rally — 12 words. The first video in the series. |
| `techniques/valley-scene.md` | The realistic valley scene — 10 techniques. "Same valley. Still just code." |
| `techniques/3d-website.md` | The 3D website (camper van) — 8 keywords. |
| `techniques/free-resources.md` | 3 free resources that fix plastic-looking renders. |
| `techniques/claude-tools.md` | 5 free Claude tools (limits, memory, files, skills, safety). |
| `skills/zeck-films-duplicate/` | The Zeck video format, structure, and story grammar. |
| `skills/make-the-film/` | How the film is built, shot by shot (+ tooling). |
| `skills/earshot/` | Sound — real, never synthesised, never swapped. |

## The videos

All from the same series (Denis Holc, three.js game races and scenes, built in
code by Claude). Each video starts from a flat, simple version and adds one
technique at a time until it looks real:

- **Snow rally** — white paper with green cones → a real snow race. Comment RALLY.
- **Desert race (NITRO)** — flat orange → a Mad Max race, 6th place → 1st. Comment NITRO.
- **Valley scene** — smooth shapes → mountains, lake, cabin at golden hour.
- **3D website** — a box → a camper van website with trees, gravel, and lamps.
- **3 free resources** — plastic renders → real materials (values, textures, tools).
- **5 free Claude tools** — Claude's limit, memory, files, skills, and safety.

## How Claude uses it

1. Read `CLAUDE.md` first.
2. Read the skills (format, craft, sound).
3. Read every technique file.
4. Apply **all** of them to the video — work through
   `techniques/ALL-TECHNIQUES.md` line by line, and do not skip any.
5. Check the finished video against the master list: every item must have a
   visible, audible, or structural effect.

## What this repo does NOT contain

- **No render-hardware instructions.** Nothing about CPU/GPU rendering, render
  farms, Kaggle, Colab, or any render machine. This repo is about what the
  video looks like, not where it renders.
- **No creepy content.** Nothing scary or disturbing. Bright, fun, realistic.
- **Nothing invented.** Every technique, resource, and tool in here comes from
  the videos or the skills. Nothing added.

## Sources

- The videos: Denis Holc (@holcdenis) — snow rally, desert race, valley scene,
  3D website, 3 free resources, 5 free Claude tools.
- The skills: the ZeckFilms skills pack (zeck-films-duplicate, make-the-film,
  earshot) — the same files delivered for the Zeck guide.
