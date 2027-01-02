---
description: >
  World visual effects. Effects are assets (VfxEffect) played through one pooled, backend-blind
  service (IVfxService); code names a cue and an owner, and the owner's VfxSet decides the look.
  Covers the system's contracts, how to add a new kind of effect, and how to build VFX Graph and
  particle effects that perform (capacity, bounds, events, pooling, prewarm, time).
when_to_use: >
  Building, wiring or reviewing any in-world effect; questions about "VFX", "VFX Graph",
  "Visual Effect", "particle system", "VfxEffect", "VfxSet", "VfxCue", "IVfxService", "hit effect",
  "impact", "trail", "prewarm an effect", or an effect that hitches, pops, vanishes at the screen edge
  or ignores hitstop.
allowed-tools: Read Edit Write Bash AskUserQuestion
---

## Overview

An effect is **data a designer assigns**, never a prefab a script instantiates. Gameplay code says
*which moment* happened and *whose* it was; it never names an effect, a prefab or a graph. That keeps
every character's look swappable in the Inspector and keeps one place responsible for pooling,
lifetimes and time.

Read the project's own VFX README first (in this project `Assets/Game/Vfx/README.md`) for the cue list
and what already plays cues. Check the project's hard rules on art sources before making any texture.

## The contracts

| Type | Role |
|---|---|
| `VfxEffect` (abstract SO) | One effect: `Lifetime`, `Prewarm`, `CreateInstance(parent)` → `IVfxInstance` |
| `IVfxInstance` | One pooled instance: `Play(context)`, `Stop(immediately)`, `IsShowing`, `SetStrength`, `SetColour`, `Release` |
| `ITickingVfxInstance` (optional) | An instance with work every frame it plays or fades (a ribbon sampling a blade): the service calls `Tick(now)` on game time after moving it with what it follows. Asked for through one `Capability<T>()` lookup |
| `VfxCue` (enum) | The cues code can name (a project may also key a set's rows on named moment assets, for moments a sequence or a character adds without a code change) |
| `VfxSet` (SO) | An owner's rows of cue → effect, with an optional tint |
| `VfxParameter` (SO), `VfxValue`, `VfxOverride` | A nameable thing to change, a number / colour / curve / gradient for it, and the pair. Effects list the parameters they answer and what each drives; unanswered ones are ignored |
| `VfxVariant` (SO) | Another effect with parameters changed and its own lifetime; never a copy of the prefab or graph |
| `VfxContext` (struct) | Position, rotation, strength 0–1, scale, colour, follow target, a second point to stretch to (`SpanTo`, a world point by an anchor through `ReachTo(anchor, point)`). Build with `VfxContext.At(...)` or `VfxContext.On(...)` |
| `IVfxService` | `Play(effect, context)`, `Play(set, cue, context)`, `Prewarm(set)`; returns a `VfxHandle` |
| Following | An effect with a follow target is stopped when that target is destroyed (a held one) or switched off (`activeInHierarchy` false, a folded head), so the aura does not hang where it was left; hiding only a renderer does not stop it |
| `VfxHandle` (struct) | `Stop`, `MoveTo`, `Follow`, `SetStrength`, `SetColour`, `IsPlaying`. A default or stale handle is safe |

```csharp
// Playing: a cue from the owner's set. No service, no set or no row all mean "nothing plays".
if (Services.TryGet<IVfxService>(out var vfx))
    vfx.Play(actor.Vfx, VfxCue.HitHeavy, VfxContext.At(point, direction, strength: 1f));

// Something held: keep the handle, stop it when the thing ends.
_flight = vfx.Play(owner.Vfx, VfxCue.Projectile, VfxContext.On(transform));
...
_flight.Stop();
```

## Rules

1. **Name a cue and an owner, never an effect.** A serialized `VfxEffect` field on gameplay code is
   right only when the effect belongs to that asset alone (a status's own aura), never for something a
   character should be able to re-skin.
2. **Never `Instantiate` or `Destroy` an effect in play.** The service pools per asset. A pool that
   grows in play is a bug: it warns, and the fix is the effect's `Prewarm`.
3. **Prewarm = the most that show at once.** Owners prewarm their set when they spawn; scene-wide sets
   go on the service's own list.
4. **A lifetime of 0 means someone holds the handle** and stops it on every way out (end, interrupt,
   disable). Never play a 0-lifetime effect and drop the handle.
5. **Lifetimes run on game time.** Hitstop and slow motion must hold an effect with its blow. An effect
   that must keep moving through a freeze is the rare exception and says so on the asset.
6. **A new cue is a new enum value at the end** of `VfxCue` (never reorder: assets store the
   number), plus a row in the README's table of what plays it.
7. **A new kind of effect is a subclass**, with a private nested `IVfxInstance`. If it needs a package,
   it lives in the VFX assembly so nothing else references that package.
8. **Optional by construction.** Every path must do nothing, without error, when the service, the set
   or the row is missing. Tests run without a service.
9. Follow `u-style` and `u-arch` as everywhere: no `Find`/`GetComponent` per play, shader and graph
   property ids cached as `static readonly int`, no allocation per play.
10. **A sound or effect tied to a moment in a clip fires when playback crosses the marker,** not when a frame lands on it,
   so a dropped frame or a fast play speed cannot skip it.

## Designing an effect

The plumbing above makes an effect playable; these make it good. A project keeps its own design doc (style, per-character
vocabularies, a weight ladder) and its review rubric; these are the general rules under them.

- **Name the driving energy and its material first.** What pushes (a blow, a gust, a sound) and what it moves (snow,
  water, sparks, dust) set the shape, the motion and the dissipation. An effect that can't answer both reads generic.
- **One lead layer.** One brightest, sharpest point the eye lands on; every other layer dimmer, softer, smaller. The body
  of an effect sits mid-value and only the contact flash spikes. Two leads fight; none reads as mush.
- **Three phases, timed apart.** An anticipation whose shape differs from the impact's, an impact that peaks early (in
  the first quarter of the effect), and a staged dissipation (core gone first, residue last). Ease fast in, slow out.
  Stepped rates per layer (a hard core on ones, softer lobes and mist on twos) read anime; uniform smoothness reads CG.
- **A weight ladder shared by the cast.** Light, medium, heavy, finisher and the biggest moment scale size, brightness,
  duration, hitstop, shake and screen accents together, by one table, so "the same level" is something a reviewer can
  measure across characters.
- **Contain or let waft, on purpose.** How far noise may carry a shape from its source is character: contained reads
  disciplined or magical, wafting reads wild or natural.
- **Many targets: one carrier, then the targets.** A shape bigger than any one target (a wave, a sweep, a ring, a field
  of columns) carries the hit; each target's impact plays as the carrier reaches it (staggered by distance only when the
  carrier really travels), with one shared number beat.
- **Many limbs or heads: a lead and alive followers.** One acts at full weight; the rest move with offsets in phase and
  return time, lighter, so the group never pulses in unison; one shared base layer ties them.
- **A moving body: a body-bound base and a wake.** The aura is spawned on the body (local or per-bone) and the wake
  emitted by measured speed in world space; a ground halo fades as the body rises and re-forms on landing. Read the
  body's real velocity: a timeline lift may not move the root.
- **What lies on a body follows its skin.** Lightning, wind or fire wound round a long or bending body is a strand laid
  along that body's own line at its own thickness, read again each frame, never a flat ring or a straight tube placed over
  it: those clip through at the first bend. Look at it from the side and at the body's widest and thinnest parts.
- **The look has one home.** A shape made by code (a bolt, a ribbon, a strand) takes its colours, texture and profile from
  the effect's material, so an edit to the look reaches it; code decides only where it runs.
- **Secondary detail has a purpose and a priority.** Dust where a foot lands, residue where a power was, light where
  something burns; dimmer than the lead, gone before the next anticipation, and removing any one never breaks the read.
- **Placed by its tail, sized by its shot.** A stroke that trails something is set back by its own length, or it runs
  ahead of what it follows. What must read from far off is larger and fewer; thin strokes and small motes turn to wire
  and specks. If it can't read at the shot's distance, bring the shot nearer before enlarging the effect.
- **Even repeats read as a pattern, not a material.** Equal spacing, equal width or a big step in tone between
  neighbours turns foam into stripes and rock into tiles. Vary spacing and size, and keep neighbours close in tone.
- **What is modelled gets lit as one body.** Cloud, water and rock built from separate cards or balls read as separate
  things. One surface with a lit side, a dark side and details that follow its shape reads as mass.
- **A held effect leaves on purpose.** Stopping one jumps its age to where its ending starts, so anything that turns or
  flows must run on the clock, never on that age, or it snaps as it is let go.
- **Judge speed in motion, in its sequence.** A flipbook that melts frame into frame goes soft, not steppy, when it has
  too few drawings; stills and rate tables miss both that and an effect that arrives after its hit.
- **Never hide what matters.** A body stays readable through its effect; a mark sits in front of what it marks; the
  contact flash is brief; large soft overlapping quads are cut back before small detail is.


Never duplicate a prefab or a graph to change a colour, a size, a curve or a length.

- One use only: overrides (parameter → value rows) and a duration on the place that plays it.
- A named, reusable look: a `VfxVariant` asset.
- One sequence alone drawing an effect another way: a row in its plan's **Redraws** (`VfxRedraws`), never a new cue, a copy of the set or a special case in code.
- While it plays: `handle.Set(parameter, value)`.

A number multiplies the authored size, speed, count or lifetime; colours, curves and gradients replace.
Every change is undone when the pooled instance is next played, so an instance kind must restore before
it applies (see `ParticleAuthored`). A new thing to drive on a particle system is one `ParticleField`
value with its capture, restore and apply; on a graph it is an exposed property and a binding row.

**A shader property per play** (a shape, a rim, an edge colour) goes through a `MaterialPropertyBlock`, never a
material copied per play or per character (a copy is a new batch and a new first-use compile):
- one block per renderer, reused; read, change, write back, so two bindings on one renderer keep each other;
- capture lazily on the first write: keep the renderer's own block (a `ParticleSystemRenderer` has a non-empty one
  of Unity's from the start, so never test "has a block" to mean "was touched") and put exactly that back;
- `renderer.SetPropertyBlock(block)` reaches every material the renderer draws, a particle trail's included (checked:
  `SetPropertyBlock(block, 1)` reaches only the trail), so list and validate properties from both shaders;
- store the property as a name picked from a dropdown read from those shaders, with a check that lists any name no
  shader it reaches has, and cache its id.

**Layers.** Tag each particle system in a prefab with the layer it belongs to (an asset, not a string or an enum),
and let a binding name a layer: then a variant can colour one layer (a character's motif) and leave the rest.

## Building a VFX Graph effect

The graph kind drives any graph through fixed names, so a graph needs no script of its own.

| In the graph | Use |
|---|---|
| Event `OnPlay` | Wire to the Spawn context's Start. Clear the default "initial event name" on the component (the effect kind does this) |
| Event `OnStop` | Wire to the Spawn context's Stop, so what is alive finishes on its own |
| Exposed float `Strength` | Multiply count, size or speed. Optional |
| Exposed Vector3 `Direction` | The blow's direction, world space. Optional |
| Exposed colour `Colour` | A tint. Optional |

**Performance, in order of how often it bites:**

- **Capacity.** Set each system's capacity to the most it can have alive, not a round thousand. Capacity
  is memory and GPU work allocated whether particles exist or not. A burst of 24 wants 32.
- **Bounds.** Culling uses the bounds. Too small and the effect vanishes at the screen edge; too large
  and it never culls. Set them by hand for a short effect (*Recorded* or *Manual*); avoid *Automatic*
  on anything short-lived, since it costs a readback.
- **Single burst over constant rate** for impacts: one `Single Burst` on `OnPlay` and nothing per frame.
- **Space.** World space for anything left behind (a trail, smoke); local space for anything that must
  stay with its owner (an aura). Mixing them is the usual cause of "it lags behind".
- **Outputs.** Prefer unlit quads; lit outputs and distortion cost far more. Soft particles need the
  depth texture; check it is enabled on the pipeline asset before relying on it.
- **Overdraw.** A few large, mostly transparent quads on top of each other cost more than hundreds of
  small ones. Trim the quad to the texture (octagon output), keep alpha low-area, shorten lifetimes.
- **Instancing.** Many copies of the same graph are batched if the asset allows instancing (on by
  default). Exposed textures and meshes that differ per instance break the batch.
- **First use.** Prewarming makes the instances at load (the graph kind keeps each one's GPU buffers
  while it waits in the pool). It does not draw them: a graph's shaders still compile the first time it
  is seen. If that shows as a spike, show the effect once during load.
- **Fade Seconds** on the asset is the longest particle life in the graph. The live-particle count is
  read back from the GPU only about once a second, so it is not used to tell when a graph has finished.
- **Fixed time step.** VFX Graph simulates on its own step (Project Settings → VFX). Fast, short effects
  can stutter at a low step; keep the default unless a capture shows a problem.

**When to use which kind:**

| Use | Kind |
|---|---|
| Thousands of particles, GPU events, strips, sampling a mesh or a texture | VFX Graph |
| A handful of particles, sub-emitters, collisions with the world, anything that must read back on the CPU, or a platform without compute shaders | Particle system |

Both are played the same way, so the choice is per effect and can change later.

## Building a particle effect

- The prefab's root is the particle system; children are played and stopped with it.
- **A velocity module keeps its axes in one mode.** x, y and z (and the three orbital axes) must all be constants, all two
  constants or all curves: mixed, Unity drops the whole module silently in the look and logs "Particle Velocity curves must
  all be in the same mode" each play (here a content test holds every family to it).
- **An effect spread by a reach keeps its beads' size.** A ring wave widened to a distance must not grow its foam: spread the
  root across the ground only, and make the systems that ride it scale by Shape (positions spread, particle size kept),
  listed on the effect, never flagged on a layer other effects share.
- **An effect scaled to a reach in metres is authored one metre wide.** The play's scale is the reach itself, so one drawn at
  its finished size runs out that many times over, passes its targets before their hits and fills the picture. Before
  drawing or replacing an effect, find what scales it; a mesh wave's shader keeps its height in metres of its own, since it
  cannot tell a spread across the ground from a change of size. Check the front reaches each target on the frame it is struck.
- `Play On Awake` off, `Stop Action` None and `Scaling Mode` Hierarchy (Shape for a layer the effect lists as keeping its size) are forced on every system as an
  instance is made, so a bought effect that destroys itself cannot break the pool.
- It is simulated one frame at birth, so a burst shows on the frame of a blow that hitstop freezes.
- `Max Particles` set to what the effect needs, for the same reason as a graph's capacity.
- `Culling Mode` Always Simulate only for effects whose timing matters off screen; otherwise Automatic.
- Colour is taken through the main module's start colour only when the asset says the effect takes one.
- A system sized per axis (**3D Start Size**, a streak 0.6 x 0.05 m) reads `startSizeMultiplier` as its X alone: a
  change of size must scale Y and Z too, or a smaller variant only shortens its streaks and keeps them as wide.
- **Never set a particle renderer's bounds** (`bounds`, `localBounds`) on a moving effect. In Play Mode the part is then
  drawn where the bounds were first set while its transform moves on (measured; not so in Edit Mode, nor with
  `Simulate`, so an EditMode render test passes). For a shape the shader bends past its bounds, draw a mesh of your own
  with `Graphics.RenderMesh` and its `worldBounds`, or accept being dropped by the straight shape.
- A trail's **Lifetime** is a share of its particle's lifetime, never seconds. A held effect's head (one particle that
  lives as long as the effect is held) needs a tiny share for a short wake, and must end when the effect stops: a
  stopped system only stops emitting, so a long-lived head keeps showing, and holds its pooled instance, until it dies.

### Drawn effects: what goes wrong

Each of these passed a glance and failed a frame-by-frame reading.

- **The first drawing is the one seen longest.** An effect is born one frame in and a hitstop then holds that frame, so a
  burst's first drawing must already be its full shape, not a dot about to open.
- **One burst is one particle.** A look or a variant that thins an effect's count can thin a single burst to nothing.
- **Sizes multiply down the chain, offsets don't.** A variant's size scales the prefab's, and a play's scales both: divide
  the size you want on screen by theirs. Metres typed as an offset stay as typed at any size.
- **An effect at a body's feet is not one at its middle.** Know which height the moment plays at before lifting a part.
- **Mesh particles are sized in the mesh's own metres.** Measure the mesh first.
- **What rides a body simulates in its space.** A flown shape or a stroke held round a hand left in world space stays
  behind, and only its trail belongs to the world.
- **A trail is the way flown.** A stretched quad behind a shot shows behind the shooter as it leaves; a particle trail can't
  be longer than the flight. Its texture starts at the head, so a sheet drawn the other way is mirrored.
- **A trail needs an end.** Cut square, it reads as a pane; it closes to a point the moment it is let go.
- **Long gap, one smooth ribbon; short gap, a few small comets.** Several thin strands read as hair, and one wide ribbon
  over a metre reads as a shell.
- **A drawing with a front turns with its flight.** Filmed the other way round, a curling wave rolls backward.
- **A ring is never flown.** Something that crosses the ground is a wave with a front; a ring is what a landing leaves.
- **What stands on the ground meets it softly**, by a depth fade or a foot drawn for it, never a flat cut.
- **Matter doesn't burn.** Earth and stone through a fire's bright core read as embers: each material has a core of its own.
- **Strokes in bundles, not a cut-out.** A burst is shaded, tapering strokes of uneven length; one solid spiked shape reads
  as clip art, and two or three loose strokes read as a mistake.
- **A held effect must be told to end.** Stopping it only stops new particles: long-lived ones play on unless ended.

## In a Timeline

VFX Graph ships a **Visual Effect Control Track**: a graph on a timeline scrubs, rewinds and previews in
Edit Mode. Use it for authored sequences (cutscenes, technique sequences) where the effect is part of
the shot. Use cues through the service for anything driven by gameplay. Particle systems scrub through
Timeline's own **Control Track**.

## Verifying

- An effect that never shows: first prove it plays (a probe of the live instances during a run) before changing its
  look. A cue or moment the owner's set does not answer plays nothing, silently; a travelling effect asks its sender's
  set, which for a flight drawn out of a foe is the foe's.
- EditMode tests with a fake `VfxEffect` cover pooling, lifetimes, handles and missing data.
- In play, read the service's playing and pooled counts after a fight: playing returns to zero and no
  "pool grew" warning appears.
- Measure with the project's frame-spike tooling before and after adding an effect to a hot moment; a
  hit effect must add no spike on its first play.

## Review checklist

- [ ] The effect answers its driving energy and material; one lead layer; three phases timed apart; its weight matches
  the shared ladder; secondary detail has a purpose; nothing it plays hides a body

- [ ] Gameplay code names a cue and an owner; no effect prefab or graph is referenced from it
- [ ] No `Instantiate`/`Destroy` of effects in play; `Prewarm` covers the most at once
- [ ] Lifetime set; a 0-lifetime effect has an owner that stops its handle on every exit path
- [ ] Graph: capacity fits, bounds set by hand, `OnPlay`/`OnStop` wired, optional properties named exactly
- [ ] Graph asset: Fade Seconds covers the longest particle life
- [ ] Particle prefab: Max Particles fits
- [ ] Nothing breaks with no service, no set or no row
- [ ] New cue appended to the enum and listed in the README

## Continuous Improvement

When the user gives a VFX rule that should hold from now on, ask "Should I update this skill file for
future sessions?" If yes, read this file and apply the smallest edit.
