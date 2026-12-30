# A New 3D Engine for AI — one line builds the shape

> **Source video:** a new 3D engine for AI (29s). The engine is never named
> on screen ("this new 3D engine", "new engine") and no creator handle is
> shown. All numbers below are **the video's own claims**, not verified by
> us.

## What the video teaches

### 1. Small and built for AI

- Blender takes 953 MB. This new engine does the modeling in 1.7 MB.
  ("1.7 MB vs 953 MB.")
- Open source, written in Rust, and built only for AI agents.

### 2. Stop writing fragile Blender code

- The old way: long, fragile Blender code
  (`bpy.ops.mesh.primitive_cylinder_add(...)`).
- The new way: the AI writes one short line, and the shape builds itself.
  The video's example: `mug = cyl | shell | handle` — and the mug builds
  itself.

### 3. The video's own benchmarks

- In its own tests, Claude's cheapest model went from **4 of 6** 3D tasks in
  Blender to **6 of 6** with the new engine.
- It starts about **77× faster** (799 ms Blender vs 15.3 ms new engine).
- **13,000+ developers starred it in 6 days** (on screen: ★ 13,635 / 13,636
  GitHub stars in 6 days).
- It is free.
- End: "What would you build first? Comment, and I'll send you the link."

## How to use this in the repo

- This is a **tool the video teaches** — a lighter way for an AI to build
  3D shapes, one short line at a time. It is NOT the render route. Nothing
  about where a video renders belongs in this repo; the render route is
  decided separately.
- The idea to take from it: **short lines that build themselves** beat long
  fragile code. When Claude builds a scene, prefer the shortest instruction
  that builds the shape, and check the result — don't write pages of fragile
  code and hope.

## The video's words (narration)

> "Blender takes 953 megabytes. This new 3D engine for AI does the modeling
> in 1.7. It's open source, written in Rust, and built only for AI agents.
> Your AI stops writing fragile Blender code. It writes one short line, and
> the shape builds itself. In its own tests, Claude's cheapest model went
> from four of six 3D tasks to six of six. And it starts about 77 times
> faster. 13,000 developers started in six days. And it's free. What would
> you build first? Comment, and I'll send you the link."
