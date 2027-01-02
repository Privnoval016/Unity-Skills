---
description: >
  Animation system patterns. Animancer backend, IAnimationDriver abstraction, IAnimationSource
  polymorphic inline embedding, AnimationConfig SO pattern, locomotion source selection.
when_to_use: >
  Implementing or reviewing character animation, wiring Animancer, defining animation clips or blend
  trees, questions about "IAnimationDriver", "IAnimationSource", "AnimationConfig", "Animancer layers".
allowed-tools: Read Edit Write AskUserQuestion
---

## Overview

Animancer is the standard animation backend for all character and world animation.
PrimeTween handles all UI animation. Never mix the two.

## IAnimationDriver Abstraction

All game systems write to `IAnimationDriver`, never to Animancer directly. It's a "publish this
frame's state" seam, not an imperative "play this def" API — the driver decides what to actually
play based on the params it receives every frame:

```csharp
public interface IAnimationDriver
{
    void UpdateLocomotion(in LocomotionParams parameters);
}
```

`LocomotionParams` is a `readonly struct` carrying everything a driver needs to pick and blend a
locomotion source without knowing anything about physics: planar speed, vertical velocity, grounded/
sprinting/strafing flags, move input magnitude, local-space planar velocity (for a directional blend),
and any current special-state variant (e.g. which landing animation is active).

`AnimancerAnimationDriver : MonoBehaviour, IAnimationDriver` is the concrete implementation. A
`NullAnimationDriver` no-op stands in for a body with no visual, so callers never need a null check.
Inject `IAnimationDriver` at the composition root. This keeps all game logic backend-agnostic.

For non-locomotion playback (combat attacks, hit reactions — anything that plays once on demand
rather than being continuously state-driven), a driver can additionally implement a narrower
capability interface exposing a direct one-shot play call:

```csharp
public interface ICombatAnimationDriver
{
    AnimancerLayer BaseLayer { get; }
    AnimancerState PlaySource(IAnimationSource source, AnimancerLayer layer, float fadeDuration, FadeMode mode = default);
    void SetRootMotionEnabled(bool enabled);
    // + AnimationEvent-relayed events (hitbox windows, cancel windows, phase-end) — see combat docs
}
```

This is the same "optional capability interface, not a bloated base interface" shape the rest of the
codebase uses (`IRootMotionSource` is another such optional capability `IAnimationDriver` can
implement) — a driver with no animator just doesn't implement the capabilities it can't support.

## IAnimationSource: Polymorphic Inline Embedding, Not Separate SO Assets

Animation playability is one `[SerializeReference]`-embeddable interface, composed inline directly on
whatever Config SO owns it — **not** a hierarchy of separate `ScriptableObject` asset types you have
to create and drag in. This matches the project's general "prefer `[SerializeReference]` over nested
SO refs" rule.

```csharp
public interface IAnimationSource
{
    /** <summary>Starts this source playing on the given layer and returns the resulting state.</summary> */
    AnimancerState Play(AnimancerLayer layer, float fadeDuration, FadeMode mode = default);
}
```

What only some sources do is a member of `IAnimationSource` with a do-nothing default, so the driver
never asks what kind of source it holds (u-arch: no type checks in game logic):

- `void Drive(AnimancerState state, in LocomotionParams parameters)`: keeps a state the source made in
  step with how the body moves. `BlendTree1DSource` sets its one float from planar speed;
  `BlendTree2DSource` sets its (right, forward) blend from local planar velocity. Nothing by default.
- `bool Releases` and `AnimancerState Release(...)`: a source with a distinct exit phase that must be
  played before the next one starts (`StartLoopEndSource`: a start clip hands off to a looping sustain
  clip, which plays until `Release()` plays the end clip; covers a charge-up held until the button
  releases). False and null by default.
- `AnimationClip ReferenceClip`: the one clip a source plays, for whatever needs its length or its
  events (an attack's timing). Null for a source that is not a single clip.

Concrete implementations, all `[Serializable]`, all embedded directly via `[SerializeReference]`:
`SingleClipSource` (one `ClipTransition`, the common case), `BlendTree1DSource` (`LinearMixerTransition`),
`BlendTree2DSource` (`MixerTransition2D`), `StartLoopEndSource` (three `ClipTransition`s: start/loop/end).

Add a new animation shape by implementing `IAnimationSource` and overriding whichever of those members
it has an answer for; never by adding a field to an existing source type or a type check to the driver.

## Clip Events: Only From the Clip Playing

Unity goes on firing a clip's `AnimationEvent`s while it fades out, and may fire one that sits exactly on a frame again on
the next. A receiver that names no clip then credits them to whatever plays now: a hit window or a cancel window opens in
an attack that never asked for it, at some frame rates and not others. So a receiver takes the whole `AnimationEvent`, not
its string, and drops one whose `animatorClipInfo.clip` is not the clip playing (or, for the same clip played again, one it
has not reached yet). When a string of attacks behaves differently filmed and played, log each event with its frame at both
frame rates before touching the attack's data.

## Blend Parameters: Direct Method Calls, Not Named Animancer Parameters

Blending is driven by the caller handing the active source this frame's parameters, **not** by
looking up a named Animancer `Parameter`/`StringAsset`:

```csharp
// Correct: the source knows what to do with them (or does nothing)
_activeLocomotionSource?.Drive(_locomotionState, parameters);

// Wrong — this project doesn't use named-parameter/StringAsset-keyed Animancer parameters at all
animancer.Parameters.GetOrCreate<float>("moveSpeed");
```

## AnimationConfig: The Locomotion Config SO Pattern

One `AnimationConfig` asset per character (referenced by that character's `CharacterConfig`), holding
a source for every locomotion mode the movement state machine always has, plus the thresholds/
durations animation selection needs — all read live so Inspector edits apply in Play mode:

```csharp
[CreateAssetMenu(menuName = "Game/Animation Config", fileName = "AnimationConfig")]
public class AnimationConfig : ScriptableObject
{
    [SerializeField] private float movingSpeedThreshold = 0.15f;
    [SerializeField] private float locomotionFadeDuration = 0.15f;

    [SerializeReference] private IAnimationSource idleSource;
    [SerializeReference] private IAnimationSource moveSource;
    [SerializeReference] private IAnimationSource strafeSource;
    [SerializeReference] private IAnimationSource sprintSource;
    [SerializeReference] private IAnimationSource jumpSource;
    [SerializeReference] private IAnimationSource fallSource;
    // ...one field per universal locomotion mode the state machine always builds.

    [SerializeReference] private CharacterAbilityAnimations characterAbilities;
    // Optional slot for a character-specific ability's own animation data (a mage's float/hover) —
    // a new universal ability gets a new field directly here; a new character-specific one gets its
    // own CharacterAbilityAnimations subclass instead of a new AnimationConfig field.
}
```

Selection is a **pure, MonoBehaviour-free static function** taking the whole config plus the current
`LocomotionParams`, kept separate from the driver specifically so it's directly unit-testable with no
Pawn/physics harness:

```csharp
public static class LocomotionSourceSelector
{
    public static IAnimationSource Select(AnimationConfig config, in LocomotionParams parameters) { ... }
}
```

Any state-machine-driven timed/variant animation choice that can't be recomputed purely from
instantaneous physics numbers (e.g. "which landing animation, snapshotted at touchdown speed, for how
long") gets its own similarly pure, separately-tested static resolver (see `LandingRecovery`) rather
than embedding that logic inline in the selector or the driver.

## Layers

`AnimancerLayer` via `AnimancerComponent.Layers[index]` — locomotion plays on the base layer, and a combat
phase plays on that same layer with the driver's locomotion selection suspended. Add an upper-body mask
layer only when an action must play over continued locomotion, as an opt-in the attack names; a layer no
action plays on is not exposed.

## Root Motion

An optional `IAnimationDriver` capability, `IRootMotionSource.TryConsumeRootMotion(out positionDelta,
out rotationDelta)` — off by default; enabled only around specific root-motion-authored sources
(a lunge, a lift-off) and fed into the motion pipeline's own `RootMotionStage`, never applied directly
by the driver. A driver with no animator (a debug visual) simply doesn't implement this interface.

## Clips: Packs, Plans and Copies

How clips get into a game:

- **Packs stay outside version control** (a git-ignored folder under `Assets/`). Nothing in the project references a
  pack file. Move a newly imported pack there through the Editor, so its GUIDs survive, and delete its demo scenes, demo
  prefabs and demo controllers. Keep its models: a pack's humanoid clips often take their avatar from its own model.
- **A character owns copies, as clip assets.** Every clip a character plays is a `.anim` of its own in that character's
  folders, named after the character and the pack's own name. A clip that lives inside a pack's FBX is copied out as a
  `.anim` (never referenced as the FBX's clip), so it retargets like any other.
- **A clip plan is the record.** One file per character lists each owned clip: name, folder, source in the pack, mirror,
  loop. An import tool copies from it; a clip is added by adding a row; a refresh keeps each clip's GUID and hand-placed
  events.
- **Look before taking.** Render a pack folder on the character's own model as contact sheets and judge every strip, not
  the names. Write down what each pack holds, what was taken for whom, and the good clips left for later, so the next
  search starts from it.

In Chains of Contract: packs in `Assets/ExternalAssets/`, clips under `Assets/Players/<Character>/Animations/<Kind>/`,
the plan `Animations/clip-plan.json` imported with `coc_clip_import`, sheets from `.claude/scripts/clipcatalog.sh
<character> <folder>`, the packs written up in `Design/combat/animation-packs/`; the steps in
`Design/combat/animation-guide.md`.

## Motion From Outside the Packs

- **Ask how it was made first.** Output of a model with learned weights is generative, even as a plain BVH.
- **Licence of the data behind it,** not only of the files; a preview character may have its own.
- **Measure before taking:** planted-foot speed and drift, one-frame pops, joint limits, loop seams, and that the
  kinds of clip needed are there at all. A large free library can hold none of them.
- **Route to a humanoid clip:** an Editor script builds the skeleton from the source's rest pose, turns it to a T-pose,
  builds the avatar, and writes muscle and root curves frame by frame (`HumanPoseHandler`). It then goes through the clip
  plan like any pack clip.
- **Check handedness:** a BVH can come into a right-handed tool mirrored.

## Questions to Ask Before Implementing

- Is this character animation (Animancer) or UI animation (PrimeTween)?
- What locomotion/ability modes does this need a source for? Does the movement state machine
  (`PawnStateFactory`) already have a matching state, or does this need a new one?
- Does it need blending (`Drive`) or a release phase (`Releases`, `Release`)?
- Is the selection logic for this a pure function of instantaneous physics values, or does it need
  its own timed/stateful resolver (like `LandingRecovery`)?
- Is this universal (every character gets it — a new `AnimationConfig` field) or character-specific
  (a new `CharacterAbilityAnimations` subclass)?
- Does this play on the base layer or an overlay layer?

## Continuous Improvement

When the user adds new animation patterns, or when this file is found to have drifted from what's
actually implemented (check the real `Assets/Game/Locomotion/Animation/` sources before trusting this
doc's own code samples): ask "Should I update this skill file?" If yes, Read
`${CLAUDE_SKILL_DIR}/SKILL.md` and apply the minimal edit.
