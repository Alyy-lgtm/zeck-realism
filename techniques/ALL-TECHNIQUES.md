# ALL TECHNIQUES — the master checklist

> **Claude: work through this list line by line. Every item must have a
> visible, audible, or structural effect in the video. No skipping. If an item
> has no effect, the video is not finished.**

52 items: 27 rendering techniques + 3 free resources + 6 Claude tools +
5 free 3D plugins + 1 AI 3D engine + 5 storytelling rules + 5 real-SFX tools.
Grouped by family. Name variants are shown — same concept, different video.

## Rendering techniques (27)

- [ ] **Procedural Noise** — V5, Snow Rally. V5: "Turns flat orange into sand." Rally: "White paper becomes snow." No flat solid colour; every surface has grain.
- [ ] **Procedural Geometry** — V1. "One box bends into a van." Real shaped geometry, never box/cube stand-ins.
- [ ] **Procedural Textures** — V1, V2. V1: "Gravel drawn by code." V2: "rock, moss and snow." Textures made by code, not flat colour.
- [ ] **PBR Materials** — V1. "Clear coat paint, glass, chrome." Real metalness and roughness per material.
- [ ] **Instancing** (V1 "GPU Instancing" / V2 "Instancing") — V1, V2. V1: "Thousands of trees and grass." V2: "a few tufts, thousands of copies." A few models copied thousands of times.
- [ ] **Shadow Mapping** — V1. "Low sun, long shadows." Directional light with shadows.
- [ ] **Soft Shadows** (V2 "Soft shadows" / V5 "Soft Directional Shadows" / Rally "Soft shadows") — V2, V5, Snow Rally. V2: "now the cliff blocks the sun." V5: "Put the cars on the ground." Rally: "The forest on the road." Soft shadows, never hard-edged.
- [ ] **Depth of Field** — V1. "Sharp van, soft background." Camera DoF — subject sharp, background soft.
- [ ] **Scroll Animation** (timed fly-in) — V1. "Floor, kitchen and bed fly in." Objects enter on cue, on the narration beat.
- [ ] **Emissive** (V1 "Emissive Materials" / V2 "Emissive + bloom" / V5 "Emissive Bloom") — V1, V2, V5. V1: "Lamps glow at night." V2: "windows and lamps glow." V5: "Now it burns." Emission + bloom — glowing things glow.
- [ ] **Displacement** — V2. "Smooth shapes become mountains." Smooth hills become real mountains.
- [ ] **Alpha-cut Foliage** — V2. "Every branch gets its needles." Leaves/needles cut by alpha, not solid blobs.
- [ ] **Subsurface Scattering** — V2, V5, Snow Rally. V2: "light shines through the flowers." V5: "Lights the flag from behind." Rally: "The snow glows." Light goes in and glows out.
- [ ] **Planar Reflection** — V2, V5, Snow Rally. V2: "the lake turns into a mirror." V5: "Gives you the race twice." Rally: "The lake is a mirror." Shiny surfaces mirror the world.
- [ ] **Animated Normals** — V2. "The water starts to move." The water's normal map moves.
- [ ] **Volumetric Fog** — V2, V5. V2: "mist on the lake at golden hour." V5: "Buries the cliffs in dust." Fog and dust in the air.
- [ ] **Normal Mapping** (Rally "Normal Maps") — V5, Snow Rally. V5: "Cuts cracks in the boulders." Rally: "Tire tracks, pressed in." Detail pressed into surfaces.
- [ ] **Roughness Map** — V5, Snow Rally. V5: "Splits chrome from rust." Rally: "Ice shines, rubber doesn't." Different materials shine differently.
- [ ] **Ambient Occlusion** — V5, Snow Rally. V5: "Darkens every gap." Rally: "Shade under the trees." Contact shadow where things meet.
- [ ] **Water Caustics** — V5. "Ripple over the sunken rocks." Light rippling through water onto rocks.
- [ ] **Fresnel Rim Light** — V5. "Traces every spike." Bright edge where surfaces turn away from camera.
- [ ] **ACES Filmic Tone Mapping** — V5. "Balances it all." Filmic tone mapping balances brights and darks.
- [ ] **HDRI Sky** — Snow Rally. "The evening comes in." A real sky lights the scene.
- [ ] **Particles** — Snow Rally. "Snow off every wheel." Particle systems for snow spray, dust, rain.
- [ ] **Volumetric Light** — Snow Rally. "Headlights get a beam." Visible light beams, not just bright spots.
- [ ] **Motion Blur** — Snow Rally. "Now it feels fast." Motion blur ON — fast feels fast.
- [ ] **Color Grade** — Snow Rally. "A game becomes a film." Compositor grade — cinema, not a raw viewport.

## Free resources (3) — fix plastic renders

- [ ] **PHYSICALLYBASED (physicallybased.info)** — Real-world material values database. Stop guessing, copy the values (metal colors, IOR of water, even ketchup).
- [ ] **ambientCG (ambientcg.com)** — Free PBR materials, HDRIs, models. CC0 — free to use without attribution, even commercially.
- [ ] **Material Maker (materialmaker.org)** — Open-source node-based procedural materials tool (200+ nodes), Substance Painter-like workflow for 0 rupees.

## Claude tools (6) — work better and safely

- [ ] **Ponytail** — Claude writes only what you need (fewer tokens, limit lasts longer).
- [ ] **Claude-Mem** — Remembers the last session, so you don't explain it again.
- [ ] **Headroom** — Makes big files smaller before Claude reads them.
- [ ] **Find Skills** — Tell it what you need and it finds the right skill.
- [ ] **SkillSpector (NVIDIA)** — Safety-checks skills before installing them. Never install a HIGH-risk skill. (Most important.)
- [ ] **Craft Anything** — Claude Code plugin: point it at any website, game or app and it recreates it in Rust. And it checks its own work — builds, compares pixel by pixel to the original, scores it, and loops until it matches (78% → 89% → 93%). Copy that loop on your own work: render, compare to the reference, score, iterate until it matches.

## Free 3D plugins (5) — the 3D Animation Stack

- [ ] **MapAnything (Meta)** — A few photos → a whole 3D world (instant 3D scene mesh).
- [ ] **Blender MCP** — Claude controls Blender directly: scenes, props, animations.
- [ ] **Hunyuan 3D (Tencent)** — 1 photo → a detailed 3D character. Static mesh — it cannot move until it is rigged.
- [ ] **UniRig** — Gives every character a skeleton (auto-rigging) — pose and animate it.
- [ ] **Poly Haven** — 8K PBR textures + pro lighting (HDRI). CC0 free — the pro-artist look.

## AI 3D engine (1) — one line builds the shape

- [ ] **New AI 3D engine (unnamed, Rust)** — 1.7 MB vs Blender's 953 MB; open source, built only for AI agents. The AI writes one short line (`mug = cyl | shell | handle`) and the shape builds itself — no long fragile code. (The video's own claims: Claude's cheapest model 4/6 → 6/6 tasks, ~77× faster startup, 13,000+ stars in 6 days, free.)

## Storytelling — open loops (5) — the script rules

- [ ] **Open loops, close loops** — Say something that makes people go "wait, what?" so they stay to find out. Then answer it.
- [ ] **Every answer opens a NEW loop** — The answer must make them go "wait, what?" again. Over and over — they physically can't leave.
- [ ] **Every line does TWO jobs** — Every line answers something AND gives something to wonder about. Every line of the short = a question.
- [ ] **Never answer everything at once** — Each beat closes one loop and opens the next: statement → question → partial answer → new question → … → final hook.
- [ ] **Retention is the proof** — If the viewer didn't scroll and stayed to the end, it worked.

## Real SFX (5) — real sounds, on the exact frame

- [ ] **Openverse** — Find real CC0 sounds: search the free API (`license=cc0`, no key), download the files. No attribution needed for CC0.
- [ ] **Earshot** — Check the fit: `listen` scores each downloaded sound against a plain description, because Claude can't hear. If nothing fits, `forge` renders it in code.
- [ ] **Real SFX** — Put it on the frame: reads the timeline, places each sound on its exact frame, keeps voice and music, ducks the effects while you're talking. Ships with 78 CC0 UI sounds.
- [ ] **Sound libraries** — Freesound (check each sound's license), Pixabay, Mixkit — free, real recorded sounds when Openverse has nothing.
- [ ] **Audacity** — Mix it: music bed under SFX at all times, duck music under the voice AND under the SFX. SFX sparse, loudest at the twist. Frame-exact sync — audio in real time with everything.

## Sources

- `desert-race-nitro.md` — V5, 12 words (Mad Max desert race).
- `snow-rally.md` — Snow Rally, 12 words (first video in the series).
- `valley-scene.md` — V2, 10 techniques (realistic valley).
- `3d-website.md` — V1, 8 keywords (camper van website).
- `free-resources.md` — V3, 3 free resources.
- `claude-tools.md` — V4, 5 free Claude tools.
- `open-loops-storytelling.md` — seo.bros, 5 storytelling rules (open loops).
- `free-3d-plugins.md` — @techlite__, 5 free 3D plugins (the stack).
- `ai-3d-engine.md` — new Rust AI 3D engine (unnamed, the video's own claims).
- `craft-anything.md` — sohail_systems, Craft Anything + the self-check loop.
- `real-sfx.md` — the real-SFX tools (Openverse, Earshot, Real SFX, libraries, Audacity), added Jan 2, 2027 on Alyy's order.
