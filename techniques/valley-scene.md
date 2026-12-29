# Realistic Valley Scene — 10 techniques

> **Source video:** Denis Holc (@holcdenis) — a realistic valley scene
> (mountains, lake, cabin) built in code only. "You asked for a realistic
> scene built with code only, but you got this. Here is what you were
> missing." End: "Same valley. Still just code. Comment + follow for the prompt."

**Use all 10. In order. No skipping.**

## The 10 techniques

| # | Technique (as the video says it) | What it does (the video's line) | Blender note (how to apply it) |
|---|---|---|---|
| 1 | **Displacement** | Smooth shapes become mountains | Displacement — smooth hills become real mountains with height and ridges. Displacement modifier / displacement node. |
| 2 | **Procedural Textures** | Rock, moss and snow | Procedural textures cover the mountains — rock, moss, and snow, by height and slope. No flat colour. |
| 3 | **Alpha-cut Foliage** | Every branch gets its needles | Alpha-cut foliage — leaves and needles cut out by an alpha map, so every branch has real shape instead of a solid blob. |
| 4 | **Instancing** | A few tufts, thousands of copies | Instancing — a few tufts of grass copied thousands of times, so you get a whole meadow. Collection instances / particle systems. |
| 5 | **Soft Shadows** | Now the cliff blocks the sun | Soft shadows — the cliff blocks the sun and casts a soft shadow. Area lights / sun with angle. |
| 6 | **Subsurface Scattering** | Light shines through the flowers | SSS shader — light shines through the flowers (and leaves, skin, snow) and glows out. |
| 7 | **Planar Reflection** | The lake turns into a mirror | Reflective surface — the lake turns into a mirror. Glossy shader, not a flat blue plane. |
| 8 | **Animated Normals** | The water starts to move | Animated normals — the water's normal map moves, so the water starts to move instead of sitting still. |
| 9 | **Volumetric Fog** | Mist on the lake at golden hour | Volumetrics — mist on the lake at golden hour. Fog in the air, not a flat background. |
| 10 | **Emissive + Bloom** | Windows and lamps glow | Emission + bloom — the cabin windows and lamps glow and bloom at dusk. |

## The video's words (narration)

> "You asked for a realistic scene built with code only, but you got this.
> Here is what you were missing. Displacement turns smooth hills into real
> mountains. Procedural textures cover them with rock, moss, and snow.
> Alpha-cut foliage gives every branch its needles. Instancing copies a few
> tufts of grass thousands of times, so you get a whole meadow. Soft shadows
> let the cliff block the sun. Subsurface scattering lets the light shine
> through the flowers. Planar reflection turns the lake into a mirror.
> Animated normals make the water move. Volumetric fog at golden hour puts
> mist on the lake, and bloom makes the windows glow. Then the sun goes down,
> and it's still the same valley, and it's still just code."
