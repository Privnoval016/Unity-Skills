---
description: >
  Writing and reviewing shaders that stay cheap and safe in a Unity URP project: what a pixel may cost given the area
  it covers, noise from a texture rather than computed, early-outs before work, uniform branches instead of keywords,
  every graphics API compiling, warm-up for every new variant, per-instance values through property blocks, ground
  marks (premultiplied, depth-biased, terrain discs), distance fields, and how to measure before and after. Each fix
  that taught something adds its lesson here.
when_to_use: >
  Writing, changing, optimising or reviewing any shader, shader include, material or renderer feature (HLSL, Shader
  Graph, URP passes), a shader that "costs too much at 4K", a hitch the first time something draws, a shader that
  breaks on another platform, or choosing between a keyword and a property.
allowed-tools: Read Edit Write Bash AskUserQuestion
---

## Overview

A shader's cost is **per pixel times the area it covers**, every frame. A shader that is free on a card is not free on
a disc three metres across seen at 4K. Read this before writing one, and again before calling it done. The project's
own numbers and history live in its performance doc (here: `Design/project/performance.md`); this skill holds the
rules, and each fix that taught something adds its rule here, never one case's details.

## Cost

- **Count what a pixel does before choosing where it goes.** List the noise calls, texture samples and loops per
  pixel, then the largest area it can cover (a full-screen layer, a field on the ground, a card). Anything that can
  cover a large area gets the cheap path.
- **Noise from a texture, not computed, on large areas.** A computed gradient noise is several hashes per call and an
  fbm three of those; a baked noise texture is one sample. Keep computed noise for small areas (a mark, a strip) and
  for what must not repeat. Check the baked texture's period against the largest area in noise cells, so the repeat
  never shows.
- **Early-out before the work.** Return transparent first when the pixel can't contribute: zero opacity (painting
  in, dried, hidden), outside the area the shape can reach (derive the bound from the shape's own properties,
  conservatively), past a wall or gap (a present flag), or outside a texture's square. Put the test before the first
  noise call, not after.
- **Work out only the parts a pixel is near.** A shape with several edges, each with its own noise, needs the noise of
  the edges within reach, not of all of them: branch per edge, with the reach taken from the edge's own widest bite. The
  image is the same to the bit, so reference renders prove it. (Four torn sides worked out beside any one of them cost a
  HUD canvas a fifth of its time.)
- **Take derivatives before the branch.** `fwidth`, `ddx` and a plain texture sample inside an `if` that differs from pixel
  to pixel are undefined (Metal and D3D disagree, and edges speckle): read them first, then branch, or sample with an
  explicit level.
- **Skip what a value makes pointless.** A width of zero, a strength of zero: skip that layer's maths with a uniform
  branch.
- **Never shade under something opaque.** Cut, switch off or order a costly layer so it is rejected; a fully covering
  screen tells the world camera to stop drawing.
- **Fewer passes, fewer layers.** Each transparent layer over an area is that area shaded again. Fold layers into one
  shader when they always draw together.
- **Detail is limited to what the buffer can show:** in a reduced-resolution pass, fade out noise finer than a few of its
  pixels, or it crawls and costs for nothing.

## Variants and warm-up

- **Options are properties and uniform branches, never new keywords.** Every keyword doubles the variants to compile,
  ship and warm. A mode chosen per material or per instance is a float the shader branches on (`_DiscRadius > 0`
  reads a disc, `0` a quad).
- **One shader, one set of vertex inputs.** A mode that needs a stream the other users don't send (a particle's centre, a
  second uv) is a shader of its own, however much maths it shares through an include: every state recorded or drawn without
  that stream logs a missing vertex input in a build, and the other users pay for reads they never make.
- **Every new shader, pass or keyword in use is warmed.** A variant compiles the first time it draws: in a build that
  is a hitch mid-fight. Record it into the warm-up (here: `.claude/scripts/tracebuild.sh`, the play merged into the
  trace; `WarmUpCoverageTests` fail until it is). If nothing in normal play draws it yet, give play a way to show it
  (here: a debug key that lays every field look). The Editor compiles as it draws, so a first-use spike seen only in the
  Editor is not proof of a build's.

- **A shader variant collection warms one target only.** A shader that writes two (`SV_Target1`) fails to compile there on
  Metal, logs an error at every launch and warms nothing: warm it through a recorded graphics state trace instead.
- **A trace warms a shader on every mesh it was drawn on.** An attribute the vertex shader declares and a mesh lacks is an
  error at warm-up even where the value goes unused: carry a mesh's extra value in a set every user has (a third value
  in uv0), not in a set of its own.

## Every platform

- **A quad turned on a canvas keeps its light where the screen has it.** A light direction or shadow offset written in
  screen terms must be turned into the quad's own frame when the quad is turned (a chain's link on a curve). Take the
  quad's axes from the derivatives of its uv and of its canvas position together (here `InkRectAxes`): a flipped screen
  y flips both and cancels on every graphics API, which derivatives of the uv alone do not.

- **Compile every pass on every graphics API in tests** (D3D, Vulkan, GL, Metal, mobile), not only the machine's own.
  A new world shader joins the compile test's list.
- **Never name a variable after an HLSL word:** `line`, `point`, `triangle`, `lineadj`, `triangleadj`, `sample`, `linear`,
  `centroid`, `precise`, `pass`, `texture`. An offline preview in another language draws it happily; Unity compiles nothing,
  and the effect is simply not there. Compile every pass before spending time on films or captures, and stop there if one fails.
- **No undefined-channel tricks:** don't read a channel a texture format doesn't have, or rely on a value a platform
  leaves undefined (an uninitialised varying, a default texture's alpha).
- **Screen derivatives come before any early return.** `ddx`, `ddy` and `fwidth` (and a plain texture sample, which uses them)
  read the neighbouring pixels; after a `return` or `discard` only some neighbours took, they are undefined, and an edge
  sparkles on one API and not another. Take the derivatives first, pass them on, then exit.
- **Default textures mean something.** `"black"` reads 0, which may be the edge of a distance field: hide the layer
  until its real texture is set rather than drawing the default.
- **Renderer features resolve shader ids, tags and property blocks on the main thread** (in setup, not in an
  initializer), and blending attachments are read-write.

## Per-instance values

- **One shared material, values per instance on a property block** (`MaterialPropertyBlock`), never
  `renderer.material` (a copy per object). Properties live in the `UnityPerMaterial` CBUFFER so the SRP Batcher
  keeps the material batched; a block costs its own draw, so set it only on what differs.
- **Write a block when its values change, not every frame, where you can;** a value that does change each frame
  (a clock, a paint-in share) is fine.
- **A global array keeps the length it is first set at** until the Editor (or the game) restarts; a longer one is cut to
  it. Raise its size in the code and the shader together, then restart before testing.
- **A block written every frame wins over anything else written to that renderer**, a debug probe or a test's value
  included: probe the source that writes it, not the renderer after it.
- **A shared clock** (the presenter's unscaled seconds as a property) when the shader must agree with other drawn
  parts or ignore the game's time scale; `_Time` follows scaled time.
- **An endless loop reads its time through one function**, never `_Time` where it is used, so a player who asked for less
  motion has every loop held still by one global.
- **Colours the theme owns** come through the theme's bindings or a role resolved in code, never baked into a
  material by script.

## Marks on the ground

- **Premultiplied blending** (`Blend One OneMinusSrcAlpha`), every channel scaled by the final opacity.
- **ZWrite off, ZTest LEqual, and a small depth bias** pulled toward the camera along the view ray, so bodies standing
  on the mark hide it without the mark z-fighting the floor.
- **On a terrain-following mesh** read positions in metres from the mark's centre (UVs), never world positions, and
  honour the mesh's present flag (past a wall or cliff) so a mark never floats or bridges a gap.
- **Distance fields for crisp shapes at any size:** sample the field, scale it to metres, and anti-alias by the
  screen derivative (`fwidth`) so no texel stairs show; keep any edge noise within the field's range so it never
  reads the clamped plateau; clip outside the field's square.
- **Make the field once and share it.** A distance field is sampled off the main thread (a worker) and baked to a
  texture once per shape, kept for every user; never per placement, never on the main thread mid-fight.

## Before changing a shader or include

- **List its users first** (materials, prefabs, scenes, code; here `coc_shader_users`, and the shaders README's
  used-by list). A default value change reaches every material that never set it.
- **A new property defaults to the old behaviour** (`0` keeps the quad), so existing users are unchanged.

## Measuring

- **Measure before and after**, a state held (a median per stretch) for steady cost and a run of first uses for
  spikes, at the play size **and** at the largest resolution shipped (per-pixel cost scales with it). Here:
  `perfhold.sh` (its `fields` mode for ground marks), `perfrun.sh`, `firstfight.sh` for a build's first fight,
  `fieldscost.sh` for the fields' GPU time in a build (two builds to compare a change).
- **A frame capped by vsync or a frame-rate limit hides GPU cost:** every stretch reads the cap. Lift both, and read how
  much longer the frame gets.
- **The GPU's reported time is not the cost of a frame** where the GPU works on two frames at once (Apple's do): it spans
  one from start to end, is longer than the frame itself, and can say a layer saves time that it costs. Judge the
  uncapped frame, once shown to be the GPU's: the CPU's threads well under it, and much shorter at a lower resolution.
- **Control for drift.** A laptop's GPU clocks down as it heats, and a run's later stretches can read twice its first.
  Measure the baseline again at the end (and interleave cases) before believing a difference; compare within a phase.
- **GPU time can't be read in the Editor.** Unity's frame timing there reports a GPU time for only a few frames in a
  hundred, and its frame includes the Editor's own windows (twice the whole frame's length): Editor frame times show a
  steady cost only when it is large against their own swing (several ms at 4K). To prove a sub-millisecond GPU saving,
  measure in a development build.
- **Compare the look too:** a capture before and after at the same frame; an optimisation that changes the look is a
  look change, asked about, not a fix.
- **Render tests by relation** (where ink lands, that it turns the right way, that it grows with its size), never a
  stored image of tuned values (the `u-test` skill).

## This project (Chains of Contract)

- **Helpers:** `Assets/Game/UI/Shaders/Includes/InkCommon.hlsl`: computed `InkFbm3`, `InkGradientNoise`, `InkFibre`; baked
  `InkBakedNoise`, `InkBakedFbm3`, `InkBakedFibre` (one sample each, period `INK_NOISE_PERIOD` 64 cells; the texture is
  built and set globally before the first scene by `InkNoiseTexture`); `InkCoverage` (derivative anti-aliasing of a
  signed distance); `InkClock` (a loop's time) and `InkMoving` (0 while Reduce Motion holds loops still). The element marks' and ground glyphs' distance field: `GlyphField` (128 px, RHalf, range 8 of a
  100-unit box), made off the main thread by `ElementGlyphPrewarm` and `GlyphFieldCache`.
- **Where things live:** world shaders `Assets/Game/Shaders/`, UI shaders and the shared include `Assets/Game/UI/Shaders/`
  (its README lists every shader with its users); effects `Assets/Game/Vfx/Shaders/` (warmed by a variant collection);
  the anime shader pack in `Assets/Privnoval-Tools/AnimeShaders/` (its own README, tier drops, `PackShaderTests`).
- **Tests:** `WorldShaderCompileTests` (every `Chains/World` shader on every API), `WarmUpCoverageTests` (the trace has
  every shader the build reaches), render tests by relation (`GroundGlyphRenderTests`, the UI's `ShaderRender`).
- **Numbers and history:** `Design/project/performance.md` ("What was found": each fix with its before and after).
- **Lessons from fixes:**
  - The fields (2026-11-20): eight cost 3.3 ms at 4K against 0.5 ms at the play size, so per-pixel times area. The
    wash already read baked noise but still made 16 reads on every pixel of its whole disc, including far outside its
    edge and deep in the fill where the edge's noise changes nothing: early-outs by the shape's own reach. The glyph
    on top computed its noise. Count reads per pixel, not only computed calls; and search a shader for the exact helper
    name before judging it (a search for `Fbm3` also matches `InkBakedFbm3`).
  - Measured in a build (2026-11-20, `fieldscost.sh`, 3456 x 2168): a first run read eight fields as +15 ms of GPU; the
    same baseline (no fields) measured again at the end read the same, because the GPU's own time doubled partway
    through the run. Eight fields really cost about 0.1 to 0.6 ms. The early-outs and baked noise saved nothing
    measurable: measure what dominates before cutting.
  - The field views' pool asset held 4 against a decided 8 (the asset was saved before the code's default changed):
    a decided number lives in the asset and a test holds it.
  - The turn order's brush slabs (2026-11-26) read as a blue haze over the sky although 95% opaque: in linear colour a
    few percent of a bright background through dark ink is a large lift. Texture meant to sit on paper (tone, tooth)
    thins the alpha; over the world, carry it in colour toward the paper and keep the core's alpha whole. Probe the
    pixels against the background before tuning by eye.
