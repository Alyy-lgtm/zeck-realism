---
name: zeck-films-duplicate
description: Make a video exactly like a Zeck Felms Short — same format, same structure, same visuals, same humour — with an original topic. Solid blue background, stylised 3D male avatar(s), real explainer that derails into absurd chaos, hard cuts, big captions. Everything realistically rendered in 3D. Use when writing a Zeck-style script, shot list, or Blender Python code.
---

# ZeckFilms Duplicate Guide — Same-to-Same Zeck-Style 3D Shorts (for Claude)

## 0. What this guide is

A complete, optimised instruction set for making a video that looks and feels **exactly like a Zeck Felms Short** — same format, same structure, same visuals, same humour — but with an **original topic**. Everything realistically rendered in 3D.

**Claude writes the script, the timed shot list, and the Blender Python code.** The render itself runs on a separate machine — the render route is NOT in this repo (see §7).

---

## 1. Who Zeck Felms is (the reference)

- YouTube Shorts creator. **1.3M subscribers, 1.1B+ total views, 337 videos** (Dec 2026). Channel created Feb 7, 2025.
- His bio: *"where curiosity meets comedy with 3D animations (NO AI). From bizarre facts to hilarious 'what-if' scenarios... always with a twist."*
- He is a **parody of Zack D. Films**. His Shorts start like a real Zack D. Films explainer, then derail into absurd chaos.
- Top video: **"How to Win Tic Tac Toe Everytime" — 98M views.**
- He posts roughly every 3 days. A new Short usually gets ~1.6M views.

## 2. The exact format (copy this)

### The structure — every video follows it

1. **HOOK.** First line states the premise as a real question or promise. *"How to win Tic Tac Toe every time."*
2. **REAL EXPLAINER.** The first half teaches something TRUE, straight, like a real explainer. Clear steps, real logic, real facts. This is what makes the derail funny.
3. **DERAIL.** The explanation suddenly breaks into absurd chaos: a weapon, an explosion, an accident, dark humour, a pop-culture cameo. The twist is visual — show it, don't just say it.
4. **END.** Abrupt cut, on the chaos. No outro, no moral, no subscribe plea inside the video.

### The formats — pick one

- **"How To Win X Everytime" — the top format.** Tic Tac Toe (98M), Memory, Limbo, Claw Machine. This is his most repeated hit.
- **"What If [absurd thing]?" — short and fast, runs best.** "What If a Flaming Eats Blueberries?" (496K). Prefer this over an explainer.
- **"How X Works" — explainers; these STALL.** "How The Cane Gun Works" (112K in 12 h), "How Rotationplasty Surgery Works" (72K in 12 h), "How Chicken Works" (37K). Do not pick this format first.
- **Rankings / comparisons.** Celebrity and animal speed rankings, military comparisons.
- **The subtitles as a gag.** "Everytime the subtitles guy FREAKS OUT for no reason" — the captions themselves are a joke.

### The humour

- **Bait-and-switch:** plausible premise → absurd escalation → impossible physics / pop-culture cameo.
- Satire, irony, exaggeration. Deadpan narration over ridiculous visuals.
- Crude / absurd is allowed (weapons, explosions, accidents, dark humour) — keep it comedic, not gory.
- The joke is always the DERAIL. If the video never derails, it is not a Zeck video.

## 3. The visuals — exactly like Zeck (the duplicate spec)

### Background — the signature

- **SOLID BLUE BACKGROUND.** Flat, solid blue backdrop. Not a full 3D room, not a landscape, not a street. The blue void IS the set — it is the most recognisable part of a Zeck video.
- **A WOODEN TABLE** when two characters sit and play or talk (Tic Tac Toe). Simple, realistic wood.
- Nothing else in the background. Blue void + one table + one prop = the whole set.

### Characters — Zeck uses DIFFERENT avatars per video (there is no single locked hero)

- **Stylised 3D male avatar(s).** Normal realistic human proportions — not lanky, not cartoonish, not blocky. Pick the avatar that fits the topic (a muscular avatar for a gym scene, an older man for another, a plain presenter for the explainer).
- **The presenter wears a PLAIN light-blue t-shirt.** (Zeck's own shirt says "ZeckFelms" — that is HIS brand name. Use a plain shirt or your own brand, never his name.)
- Outfit follows the scene, not a fixed costume: sometimes sunglasses + chain, sometimes pink shirt + blue shorts, sometimes shirtless in red shorts.
- Faces: readable, expressive, deadpan. Exaggerated expression on the punchline (shock, smug, panic).
- **Realistic 3D:** real skin material, real hair, real cloth, real proportions. Not flat, not blocky, not plastic-looking.

### Props — realistic 3D, real geometry

- Every prop is a REAL 3D object with correct shape, material, and scale. Wooden tic-tac-toe board, red X pieces, green O pieces, a German sticky grenade, a stack of iPhones, a gym cable machine, a skeleton.
- **NO boxes / cubes as stand-ins. NO flat planes. NO half-built props.** Everything realistically 3D.
- One clear prop per beat. The prop carries the joke.

### Camera

- Locked-off medium / wide shot. Characters big in frame, centred on the table or the prop.
- **Hard cuts on every beat, exactly on the word.** No slow zoom, no drift, no whip pan, no orbit.
- 9:16 vertical, 1080×1920, 30 fps.

### Captions

- Big, bold, readable, synced to the voice. Sometimes the subtitles are a gag themselves.
- Alyy adds captions himself — deliver WITHOUT burned-in captions, lower third clear.

## 4. Script — write it like Zeck

- **Length:** ~20–30 seconds, ~90–100 words, ~13–17 lines.
- **First line = the hook** (the question, or the "How to win X" promise).
- **First half: TRUE, teachable steps.** Real logic, real facts. Write it so a viewer believes it is a real explainer.
- **Second half: the absurd twist.** A weapon, an explosion, an impossible object, a cameo. It must be VISUAL.
- **End abruptly.** No moral, no summary.
- **Write the twist FIRST, then build the real explainer backwards to set it up.** If the twist is weak, the video is weak — rewrite the twist, not the setup.

## 5. Voice and audio

- **Narrator:** one calm, clear male voice, steady, deadpan. (For Alyy's videos: Mike Mercer, ElevenLabs.) Never Alyy's own voice.
- **Captions follow the ACTUAL voice wording**, not the script — if the take differs from the script, the edit follows the take.
- **SFX: sparse, loudest at the twist.** Explosion, thud, sting on the derail. A whoosh on a hard cut. Never a constant music bed.
- **Master to −14 LUFS.** Voice speed per project (1.1x / 1.2x) — set it explicitly, never assume.

## 6. Production pipeline — Claude writes, a separate machine renders

1. **Pick a format + an ORIGINAL topic.** (Copy the structure, never the topic. Your topic must be new.)
2. **Write the script** (~90–100 words), twist first. Get it approved.
3. **Voice take** (Mike Mercer). Get exact word timings from the ACTUAL take, not the script.
4. **Timed shot sheet.** One row per shot: time range, camera, character, prop, set, exact voice line, SFX. Write it BEFORE rendering. Every still must literally prove its script line.
5. **Stills first (GATE).** One still per shot. Full QC on every still. Fix failures, re-render, do not proceed until the set passes.
6. **Render in segments** (2–3). Checkpoint each segment, download its frames IMMEDIATELY when it finishes (sessions die and wipe working files).
7. **Audio mix.** VO + SFX, sparse, loudest at the twist.
8. **Assembly.** Concatenate segments + black tail, loudnorm −14, NO burned-in captions. NEW filename per fixed delivery (never overwrite a delivered file).
9. **Full QC.** View EVERY frame. Alyy does the verdict, never the QC.
10. **Deliver.** Alyy judges on his phone.

## 7. Render — what it looks like (the route is NOT in this repo)

- **Engine: Blender Cycles (realistic), 1080×1920, 30 fps. Denoise ON.** "Grainy nah hoo" — renders clean, verified at full resolution.
- **The render route is NOT in this repo.** Where the video renders (which machine, which service) is decided separately — see the separate render setup repo. This repo is about what the video looks like, not where it renders. Do not add render-route instructions here.
- **Accessories BONE-parented to head/neck.** Never static world-space fitting — they slide across the face on any head tilt.
- **Tools:** Blender 4.2.23, MPFB2, sculta (props), jolteon (stills QC), hullyeah, bonedry.

## 8. Skills and tools — what is in the pack, and what runs where

**Skills in the pack (these are instruction files Claude reads — they make Claude write better code):**
- **zeck-films-duplicate** — this guide. The Zeck format, structure, visuals, humour, script, pipeline, render look, gates. Start here for every Zeck video.
- **make-the-film** — how to make a short film end to end from an open brief (find the story, proof the biggest doubt, build the film).
- **earshot** — SFX method: how to pick / generate the right sound for each beat from words (explosion, thud, whoosh, sting). The earshot TOOL itself (a 593 MB venv) runs on Iggy's machine, not on Claude's phone — Claude only needs these instruction files.

**Skills NOT in the pack (on purpose — they would push Claude AWAY from Zeck):**
- **video-shotcraft, motionmaxxing** — product promos / motion graphics (Remotion, HTML, HyperFrames). NOT Zeck 3D. Including them would make Claude build a promo look instead of a Zeck video.
- **orbital, stage-type-motion** — different looks (a CRT-TV project, kinetic typography). NOT Zeck.
- **3dviz-pro-max** — Three.js, not Blender. NOT Zeck.
- **in-this-town, ricksclips_shorts, brand_war_tweet_shorts, rankio_reels** — different lanes, not Zeck.

**Tools (these are programs — they run on Iggy's machine during the render, they cannot be "added" to Claude):**
- Blender 4.2.23 + MPFB2 (characters), sculta (props), jolteon (stills QC), hullyeah, bonedry. Render route is NOT in this repo (see §7).
- **The honest line:** skills make Claude WRITE better scripts and code, but no skill gives Claude a GPU. The video itself (the render) still runs on a separate machine.

## 9. Gates — never break these

- **Never send a video you know is flawed.** Fix first, send only after your own verification passes. Alyy does the verdict, never the QC. Never deliver a batch without viewing EVERY frame.
- **Everything realistically 3D.** No boxes / cubes / flat planes. No AI video (Flow / Veo = slop). No zoompan (never animation). No dark / creepy / empty scenes.
- **No burned-in captions. No Alyy voice. No paid route.**
- **A stop is a hard stop, never a pause.** When Alyy says "Bro wait", "No Wait", "Wait", or "now listen", stop instantly and listen. When he ends a task, stop it completely and say plainly what stopped and that nothing is still running — only his explicit reopen restarts it.

## 10. Worked example — Tic Tac Toe (98M views, the template)

- **Hook:** "How to win Tic Tac Toe every time."
- **Set:** solid blue background, wooden table, blue tic-tac-toe board, red X pieces, green O pieces.
- **Characters:** two animated male characters at the table; narrator in a light-blue shirt.
- **Real explainer:** start in a corner (doubles your chances); if the opponent starts in a corner, play the opposite corner; block the centre; take the last corner → two winning paths at once.
- **Derail:** if the opponent starts in the centre, "use a German sticky grenade" — he produces the grenade, throws it, a huge fiery explosion fills the screen.
- **End:** abrupt, on the explosion.
- Copy the STRUCTURE, never the topic. Your topic must be original.

## 11. How to use this in Claude Code

- **As a prompt:** paste this whole file into Claude Code at the start of a video task, then say: "Make a Zeck-style Short about [your topic] — write the script, the timed shot list, and the Blender Python code for the stills."
- **As a skill:** save this file as `SKILL.md` inside a folder named `zeck-films-duplicate` under `.claude/skills/` (or the claude-skills repo).
- **Ask Claude for:** script + timed shot list + Blender Python code (scene, character, camera, prop, render settings) + SFX plan. **Do NOT ask for the rendered video** — Claude has no GPU; the render runs on a separate machine (route not in this repo).
- **Workflow:** Claude writes script → Alyy approves script → Claude writes shot list + Blender code → stills render on a separate machine → Alyy approves stills → full render on a separate machine → audio mix → assembly → Alyy verdict.
