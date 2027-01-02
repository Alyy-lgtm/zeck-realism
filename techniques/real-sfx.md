# Real SFX — where the real sounds come from, and how they land on the exact frame

> Zeck's rule, from `skills/earshot/`: **sound is real, never
> synthesised, never swapped.** Every SFX in the video is a real recorded
> sound, placed on the exact frame. These are the tools that do that.
>
> Added Jan 2, 2027 on Alyy's order — the SFX source for Zeck videos.
> This is the one exception to the repo's "nothing added" rule.

## The 3-tool pipeline — Openverse → Earshot → Real SFX

> From a viral creator reel (artem.novitckii, Dec 2026): **Openverse
> finds the sounds, Earshot checks which one fits, and Real SFX puts it
> on the exact frame.** All three are free and open source.

| # | Tool | Repo | What it does | Cost |
|---|---|---|---|---|
| 1 | **Openverse** | [WordPress / openverse](https://github.com/WordPress/openverse) (1,505★) | WordPress's search engine for openly licensed media. Indexes **5M+ audio files** (Wikimedia Commons, Jamendo, Freesound). **Free public API, no key needed:** `https://api.openverse.org/v1/audio/?q=SEARCH_WORDS&license=cc0` (anonymous: 20 requests a minute, 200 a day). Claude searches and downloads the files on its own. **Always use `license=cc0`** — CC0 needs no attribution; other licenses do. | **Free** |
| 2 | **Earshot** | [Leonxlnx / earshot](https://github.com/Leonxlnx/earshot) (8,376★, MIT) | **Already in this repo** — see `skills/earshot/`. "Sound effects for coding agents: ask in plain words and earshot renders the sound in code. CPU-only, no audio files." Two jobs: **`listen`** — runs two listening models on your laptop and scores each downloaded sound against a plain description like "a short airy swipe whoosh", because Claude can't hear; **`forge` / `sfx` / `kit`** — renders a sound in code (252-sound bank) or a whole sound kit at once when nothing fits. Needs Python 3.10+ and ffmpeg / ffprobe. | **Free** |
| 3 | **Real SFX** | [Clipwing / skills](https://github.com/Clipwing/skills) (452★) — folder `skills/real-sfx` | A free Claude Code skill. Finds the moments in your video that need a sound, puts each one on the **exact frame**, keeps your voice and music, and lowers the effects while you're talking. Ships with **78 CC0 UI sounds**; bring your own library for the rest. Scripts MIT, bundled UI sounds CC0. Install: `git clone https://github.com/Clipwing/skills.git clipwing-skills`, then copy `skills/real-sfx` into `~/.claude/skills/real-sfx` and restart Claude Code. | **Free** |

**How the pipeline runs for one video:**

1. **Openverse finds** — Claude searches the API for each beat's sound
   (`q=whoosh&license=cc0`, `q=impact&license=cc0`…) and downloads the
   CC0 files into `sfx/`.
2. **Earshot checks the fit** — `listen` scores every downloaded file
   against the beat's plain description and keeps only the best fit. If
   nothing fits, `forge` renders the sound in code.
3. **Real SFX puts it on the frame** — it reads the timeline, places
   each picked sound on its exact frame, and hands back a new MP4 + a
   separate SFX WAV + a report of which sound went where.

**Do not confuse the names:** the earshot repo also has a skill called
**real-sound** (same job, from Leonxlnx/earshot — already in
`skills/earshot/skills/real-sound/`). The reel says **Real SFX**
(Clipwing/skills) — use that one.

## Ready-made SFX libraries (free, no subscription)

When Openverse has nothing, or you need a sound fast — check the license
on every sound before using it:

- **Freesound** (freesound.org) — 500k+ samples. Free, but each sound
  has its own Creative Commons license — CC0 needs no attribution, others
  do. Check before using.
- **Pixabay** — sound effects + music, free, no attribution needed.
- **Mixkit** — free sound effects + music, free license.

## Mixing — Audacity (free, open source)

**Audacity** (audacityteam.org) — the free, open-source audio editor.
The mix rules for a Zeck video:

- **Music bed under SFX at all times** — duck the music when an SFX
  plays.
- **Duck under the voice too** — Zeck has narration, so the music ducks
  under the voice AND under the SFX. (Real SFX does this automatically
  while you're talking.)
- **SFX sparse, loudest at the twist** — a few sounds, placed exactly,
  not a wall of noise. The twist gets the loudest sound in the video.
- **Frame-exact sync** — every sound lands on the frame its action
  lands on. Audio in real time with everything — SFX, animations,
  camera cuts.

## What is NOT in here — and must NOT be used for Zeck

- **No 8-bit synth tools.** BeepBox, JummBox, Furnace, FamiTracker
  (chiptune music) and ChipTone, jsfxr, Bfxr, sfxr (synthesised retro
  SFX) are the pixel-art lane's tools. They make synthesised sounds —
  Zeck's rule is **real, never synthesised**. Never use them in a Zeck
  video.
- **No paid audio.** jsfxr Pro ($3/mo), Suno, Splice, Epidemic Sound,
  Artlist — subscriptions. Never buy them. The free tools above are
  enough.
