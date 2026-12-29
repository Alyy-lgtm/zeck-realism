# Desert Race — "NITRO" (Mad Max) — 12 words

> **Source video:** Denis Holc (@holcdenis) — a Mad Max desert race in three.js.
> "You asked AI for Mad Max. You got this. Don't type 'make it realistic'.
> Use these 12 words." Position climbs 6th → 1st as the techniques are added.
> End: "Same race, twelve words later. Comment NITRO for all twelve prompts."

**Use all 12. In order. No skipping.**

## The 12 words

| # | Technique (as the video says it) | What it does (the video's line) | Blender note (how to apply it) |
|---|---|---|---|
| 1 | **Procedural Noise** | Turns flat orange into sand | Noise texture on the ground — no flat solid colour; the sand has grain and variation. |
| 2 | **Normal Mapping** | Cuts cracks in the boulders | Normal map on rocks and ground — cracks and surface detail pressed into the surface, not flat colour. |
| 3 | **Roughness Map** | Splits chrome from rust | Roughness per material — chrome shines, rust doesn't. Never one roughness for the whole scene. |
| 4 | **Ambient Occlusion** | Darkens every gap | AO on — contact shadow where parts meet, in gaps, under the cars. Nothing floats. |
| 5 | **Soft Directional Shadows** | Put the cars on the ground | Soft shadows from a directional light (sun with angle) — the cars sit on the ground, with long soft shadows. |
| 6 | **Subsurface Scattering** | Lights the flag from behind | SSS shader — light passes through the flag (and skin, snow, wax) and glows out the other side. |
| 7 | **Planar Reflection** | Gives you the race twice | Reflective surface — the water / wet ground mirrors the cars and the cliffs. Glossy shader, not a flat blue plane. |
| 8 | **Water Caustics** | Ripple over the sunken rocks | Caustics — light rippling through water onto the rocks below. Cycles caustics, or a caustics texture. |
| 9 | **Fresnel Rim Light** | Traces every spike | Fresnel rim — a bright edge on every spike, rock, and car outline where the surface turns away from the camera. |
| 10 | **Volumetric Fog** | Buries the cliffs in dust | Volumetrics — dust and fog in the air, so distant cliffs fade into haze. |
| 11 | **Emissive Bloom** | Now it burns | Emission + bloom — the fire and exhaust glow and bloom, so they burn instead of looking like plastic. |
| 12 | **ACES Filmic Tone Mapping** | Balances it all | Filmic tone mapping in Color Management — balances the brights and darks so the whole image holds together like film. |

## The video's words (narration)

> "You asked AI for Mad Max. You got this. Don't type make it realistic. Use
> these 12 words. Procedural noise turns flat orange into sand. Normal mapping
> cuts cracks in the boulders. A roughness map splits chrome from rust.
> Ambient occlusion darkens every gap. But the car is still floating. Soft
> directional shadows put them on the ground. Subsurface scattering lights the
> flag from behind. Now the water. Planar reflection gives you the race twice.
> Water caustics ripple over the sunken rocks. Fresnel rim light traces every
> spike. Volumetric fog buries the cliffs in dust. One car left, but the fire
> looks like plastic. Emissive bloom, now it burns. ACES filmic tone mapping
> balances it all. Same race, 12 words later."
