# Snow Rally — "RALLY" — 12 words

> **Source video:** Denis Holc (@holcdenis), Instagram reel Dec 26, 2026 —
> a snow rally racing game in three.js, written in code by Claude Opus 5.6.
> "You ask AI for a snow rally and you get white paper with green cones."
> End: "Same road, twelve words later. Comment RALLY for the 12 prompts and
> the game."

**Use all 12. In order. No skipping.**

## The 12 words

| # | Technique (as the video says it) | What it does (the video's line) | Blender note (how to apply it) |
|---|---|---|---|
| 1 | **Procedural Noise** | White paper becomes snow | Noise texture on the snow — no flat white; the snow has grain and variation. |
| 2 | **Normal Maps** | Tire tracks, pressed in | Normal map on the snow and road — tire tracks pressed into the surface. |
| 3 | **Roughness Map** | Ice shines, rubber doesn't | Roughness per material — ice shines, rubber doesn't. Never one roughness for all. |
| 4 | **Ambient Occlusion** | Shade under the trees | AO on — shade where trees, cars, and objects meet the ground. Nothing floats. |
| 5 | **HDRI Sky** | The evening comes in | HDRI environment for lighting — a real sky lights the scene and sets the mood and the colour of every shadow. |
| 6 | **Soft Shadows** | The forest on the road | Soft shadows — the forest casts its shadows across the road. Area lights / sun with angle. |
| 7 | **Planar Reflection** | The lake is a mirror | Reflective surface — the lake mirrors the sky and the trees. Glossy shader, not a flat blue plane. |
| 8 | **Subsurface Scattering** | The snow glows | SSS shader — light goes into the snow and glows out. Snow, skin, and wax glow at the edges. |
| 9 | **Particles** | Snow off every wheel | Particle system — snow spray off every wheel, dust, rain. The small moving things that sell motion. |
| 10 | **Volumetric Light** | Headlights get a beam | Volumetrics — headlights get a visible beam, fog catches the light. Light has a body. |
| 11 | **Motion Blur** | Now it feels fast | Motion blur ON — fast moves smear slightly, so speed feels fast. Without it, speed looks frozen. |
| 12 | **Color Grade** | A game becomes a film | Compositor grade — filmic tone mapping, contrast, warm/cool balance. Cinema, not a raw viewport. |

## The video's words (narration)

> "You asked AI for a snow rally. It gave you this. Make it look real won't
> help. Say these twelve words. Procedural noise turns white paper into snow.
> Normal maps press tire tracks in. Roughness map makes ice shine, rubber
> doesn't. Ambient occlusion shades under the trees. But the light is still
> wrong. An HDRI sky brings in the evening. Soft shadows lay the forest across
> the road. Now the lake. Planar reflection makes the lake a mirror.
> Subsurface scattering makes the snow glow. Particles throw snow off every
> wheel. Volumetric light gives headlights a beam. One car left, but it
> doesn't feel fast. Motion blur — now it feels fast. Color grade — a game
> becomes a film. Same road, twelve words later."
