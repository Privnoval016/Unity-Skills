---
description: >
  Unity architecture principles. MonoBehaviour split, ScriptableObject roles, Service Locator,
  event routing, data-driven design, performance rules, design patterns. Loaded when designing
  or reviewing any Unity system.
when_to_use: >
  Designing a new feature or system, choosing a ScriptableObject role, wiring services, selecting
  a design pattern, questions about "how to structure", "singleton", "event bus", "data-driven",
  "performance", "ZLinq", "no magic numbers", "service locator", "MonoBehaviour split".
allowed-tools: Read Edit Write AskUserQuestion
---

## Overview

These rules apply to every system in the project. For design pattern details see
[patterns-ref.md](patterns-ref.md). For the Extensions library see [extensions-ref.md](extensions-ref.md).

Also check for a project-level docs folder at the repo root (commonly named `Design/`, `.project-docs/`,
`ProjectDocs/`, or `docs/` — the exact name varies per project). If one exists, consult it before
proposing an architecture decision — it may already document which packages are installed, which
libraries own which responsibility, and prior decisions that should constrain the choice.

## Scene Assembly

Never write Editor tooling (`[MenuItem]` scripts, programmatic `GameObject`/`Canvas`/`RectTransform`
construction, `EditorSceneManager` scene generation) to assemble scene layout on the user's behalf
— even when it seems like it'd save time or reduce manual-step risk. Scene assembly (Canvas
hierarchies, dragging component references, wiring Inspector fields) is the user's to do by hand in
the Editor. Give clear step-by-step instructions instead — what to create, where, how to wire it —
and let them build it themselves.

## MonoBehaviour Split (strict)

MonoBehaviours **only** do:
- Declare `[SerializeField]` references to SOs and scene objects
- `Awake` / `Start`: create plain C# systems, call wiring methods
- `Update` / `FixedUpdate`: dispatch into plain C# systems
- `OnEnable` / `OnDisable`: subscribe / unsubscribe events

**All logic lives in plain C# classes.**

`MonoBehaviourUpdatable` (Extensions.Other) gives plain C# generic/reusable classes access to
Unity's update loop via a proxy MonoBehaviour. For a dedicated per-feature class, a normal
MonoBehaviour is fine if creating a proxy is more awkward.

## ScriptableObject Roles

One role per SO. Never mix.

| Role | Purpose | Key rule |
|------|---------|----------|
| **Config SO** | Immutable designer parameters | `OnValidate()` for derived values; `[HideInInspector]` on derived fields; must never store mutable runtime state |
| **Factory SO** | `CreateXxx()` → new runtime object | `UpdateXxx(instance)` hot-patches live instances |
| **Data Provider SO** | Asset lists/sequences | `IReadOnlyList<T>` lazy property; `OnEnable()` clears cache |
| **Event Channel SO** | `Raise()` + `Register()`/`Deregister()` | Designer-accessible bridge between scenes |

`[CreateAssetMenu]` on every concrete Config / Factory / Data Provider SO.

## Service Locator

```csharp
Services.Get<T>()         // throws if not registered — coding error, not null-fallback
Services.Register<T>(T)
Services.Unregister<T>()
```

`T` must implement `IService` (empty marker interface). `ServiceBootstrapper : MonoBehaviour`
registers all core systems in `Awake()` via serialized Inspector refs.

- Prefer over singletons everywhere.
- **Never use Zenject or heavy DI frameworks** unless explicitly requested.
- Composition roots (PlayerController, scene roots): wire via serialized Inspector refs + method injection.

## Event Routing

Pick in this order:

1. **`EventBus<T>`** (Extensions.EventBus): global broadcast where sender doesn't know subscribers.
   Always pair `Register` in `OnEnable` with `Deregister` in `OnDisable`.
2. **C# events** (`event Action<T>`): tightly coupled components in the same system.
3. **SO Event Channels**: when designers need to wire event bridges in the Inspector across scenes.

No `UnityEvent` fields for component wiring.

## Interfaces

Place interfaces in the same module folder as the system they describe.
Inject the interface, never the concrete type.

### No hanging fields — split optional capabilities into narrow interfaces

When a multi-implementer interface would need a property or method that's genuinely meaningless
for some implementers, don't add it to the shared interface for everyone to answer. Split it into
its own narrow, optional capability interface instead, and let only the implementers that truly
have that capability implement it.

A concrete worked example from `Assets/CombatEngine`: `ITurnAction` is implemented by
`TechniqueAction`, `ItemAction`, `SkipTurnAction`, `JointTechniqueAction`, and others. Not all of
them have an owner, a resource cost, or a Joint Technique priority — `SkipTurnAction` has none of
the three; an owned technique has the first two. Rather than bloating `ITurnAction`
with `Owner`/`CostResource`/`CostAmount`/`JointPriority` fields that most implementers would have to
either fake or ignore, each became its own interface — `IOwnedTurnAction`, `ICostedTurnAction`,
`IJointTechniqueParticipant` — implemented only by whichever classes genuinely have that concept.
`ITurnAction` itself stayed exactly as small as it was. `IFrontend` already followed this same
pattern before this: it's composed from `IActionSelectionPort` / `ITargetSelectionPort` /
`IJointPartnerSelectionPort` / `IJointTechniqueSelectionPort` rather than being one flat interface —
treat that composition as the reference shape for how a "many small ports" interface should look.

This generalizes beyond `ITurnAction`: whenever a new multi-implementer interface would need a
member only some implementers can meaningfully answer, reach for a narrow optional-capability
interface instead, by default — not just when someone happens to notice the smell.

### Prefer a small interface + named strategy classes over a bare multi-parameter `Func`/enum

When behavior needs to be pluggable ("who owns this," "which condition applies," "how should this
be resolved"), reach for a small single-method interface with a few named concrete implementations
— not a bare `Func<A, B, C>` (positional parameters can't be documented or named at the call site,
so a three-`IActor`-parameter `Func` reads as noise) and not a closed enum (can't express "wraps
this specific pre-existing object" or "here's a fully custom case," and adding a case means editing
the enum's every switch statement instead of just adding a class). This is the same shape as
`IActionValueSource`/`StandardSpeedSource`/`FixedIntervalSource`, `ITargetOrigin`/`CasterOrigin`/
`EntityOrigin`, and `IJointPartnerEligibility`/`ProximityJointEligibility` already establish
elsewhere in this codebase — apply it by default, not just where it already exists. Worked example:
`Core/Effects/IEffectOwnerSelector.cs` (`ResolveOwner(IActor caster, IActor target)`) replaced an
earlier draft's `Func<IActor, IActor, CombatContext, IModifierDuration>` parameter on
`ApplyModifierEffect`/`ApplyStatusEffectEffect` — `BearerOwnsEffect`/`CasterOwnsEffect` read clearly
at the call site, and `FixedOwner(owner)` covers "wraps a specific pre-registered actor" (even a
synthetic one, like a Domain's own pseudo-actor in the turn queue) without needing a new enum case.

### Reach for a generic type parameter when a primitive is genuinely reusable across trigger types

Don't hardcode a primitive to the one trigger/event/key type it happens to be needed for today if
the underlying mechanism doesn't actually care what that type is — make it generic instead, so the
next caller with a different trigger type reuses the same class rather than a near-duplicate.
Worked example: `Core/Modifiers/EventScopedDuration.cs`'s `EventScopedDuration<TEvent>` advances an
inner duration only when a matching `CombatEventBus` event fires. The only concrete need today is
"advance on a specific actor's `TurnStartEvent`" (exposed as the non-generic
`EventScopedDuration.OwnerTurns(...)` convenience, the same companion-class-alongside-the-generic-type
shape as `Task`/`Task<T>`), but nothing about the class itself is turn-specific — a future "expires
when a specific actor is defeated" or "expires when a named status is removed elsewhere" trigger
reuses the identical generic class with a different `TEvent` and predicate, not a parallel
`DefeatScopedDuration` written from scratch.

### Default interface members and a shared base

When an interface gives a member a default body (a no-op `Entered`, a `false` capability), a class that inherits the
interface only through a base class gets the interface's default, not its own public method of the same name, unless
it names the interface itself. A base class that implements the interface and a subclass that "overrides" by declaring
the same public method silently run the default: the subclass's method is never called through the interface. Fix it
one of two ways: the base implements the members as `virtual` and subclasses `override` them; or each subclass
re-declares the interface (`class Live : LiveBase<Kind>, IBehaviour`) so its own methods map. Have a test that calls
through the interface, never only through the concrete type: it is what caught this when three live classes were
folded onto one base (a fall stopped landing and only the behaviour's tests failed).

### No type checks in game logic

Branching on what something *is* (`is`, `as`, `OfType<T>`, `GetType()`, a `switch` on type) is a
code smell: it is logic that must be found and edited whenever a subtype is added, and it fails
silently when one is missed. The owner's rule (2026-10-13) is that game logic contains none.

| What you were about to write | Write this instead |
|---|---|
| `if (x is ConcreteA) … else if (x is ConcreteB)` | A virtual or interface member each subtype answers |
| `(x as Concrete).Member` (a downcast to reach something) | Move the member up to the declared type, with a default if most do nothing |
| A `switch` over a family to describe or display it | The object carries its own key and values; the reader looks the key up in a table |
| `x.GetType().Name` as a label | A `Label` member |
| A member most implementers would fake | A narrow optional interface (above), asked for through **one named lookup** |

**Optional capabilities are asked through one lookup, never a bare `is`.** A narrow optional
interface is still the right shape for a member most implementers lack; what changed is how it is
asked for. A bare `x is ICapability` sees only the outermost object, so it breaks the moment the
object is wrapped, and it scatters the check. Give each family one lookup and use it everywhere.
Worked example: a fight's actions wear decorators (`OwnedAction`, `AuthoredAction`,
`VariantAction`), each implementing `IActionDecorator { ITurnAction Inner }` and forwarding only the
five members of `ITurnAction`; code asks `action.Capability<ICostedTurnAction>()`, which walks the
wrappers and returns the first that has it or null. A new wrapper never forwards a capability and a
new capability never touches a wrapper. Before this, three wrappers each re-declared cost, preview,
description and ten targeting members, and four direct `is` checks silently returned nothing for a
wrapped action until a guard test (`TypeCheckGuardTests`, which scans the source) caught them.
When you clear a family of type checks, add or extend such a guard so it cannot regress.

**Where a type check stays:** casts the engine's own APIs force (`transform as RectTransform`,
Timeline tracks and bindings, Animancer states, Input System devices, Editor `target as X`), generic
registries keyed by type (a service locator, an event bus), `Equals(object)`, the one lookup helper
itself, and tests.

**Before adding a type named after one character, technique or use**, find the general mechanism:
the owner's rule is that a character's mechanic is never an engine concept if a general one will
do. Worked example: Byakuza's stances were built with no stance type: a stance is a status that
lasts until removed, changing it is two ordinary effects, a starting stance is a passive, and a
technique's two forms are rows of conditions on its user (`VariantAction`), the same conditions the
stat pipeline already used.

## Namespace Scope

A new system gets **one** namespace for its entire folder tree (e.g. `CombatEngine` for everything
under `Assets/CombatEngine/`, however many subfolders it grows), not one namespace per subfolder.
Decide this once, up front, when the system is first scaffolded — see the `u-style` skill's
Namespaces section for the full rule and reasoning.

## Data-Driven Design

- No magic numbers or hardcoded strings anywhere. Every tunable parameter on a SO with `[Tooltip]`.
- No string-based references to scenes, tags, audio clips, or layers. Use typed constants, enums, or SO refs.
- `[SerializeReference]` for polymorphic inline embedding — prefer over nested SO asset refs for
  conditions, ability phases, and strategy objects.
- Odin Inspector fully: `[MinMaxSlider]`, `[ShowIf]`, `[FoldoutGroup]`, `[InlineEditor]`, `[Required]`, `[ValidateInput]`.
- `OnValidate()`: derive low-level constants from designer-friendly inputs. Derived = `[HideInInspector]`.
- `[FormerlySerializedAs("oldName")]` on renamed fields to preserve existing asset data.
- Enums for categorization only. `[SerializeReference]` + interface when type choice implies behavior.
- **One asset per thing, never a table of things in code.** Per-character (per-enemy, per-weapon) data
  is an asset beside what owns it, read by one general tool or system. Adding a character must mean a
  new asset, not a code edit. Editor tooling counts: a builder holding every character's rows in a C#
  array is the same mistake as a runtime one.
- **No typed keys.** An Inspector reference is an asset or a dropdown of what exists (Odin
  `ValueDropdown` over the real choices). An id that only links two things a tool writes itself is a
  private constant, never a field. A name that follows from structure is derived (a chain's step is
  `Light_2`), not typed.
- **Knobs are data; reuse the engine's own types.** A value a designer might want different per
  character (aim, timing shares, buffer seconds, fall limits) lives on the data, not as a tool's
  constant. Where the engine already has a type for it (`AimProfile`, `HitSpec`, `SocketDefinition`),
  hold that type rather than parallel fields.
- **A behaviour that varies is a strategy, not a switch.** Two ways of doing a thing (a blade window, a
  bow release, a landing burst) are implementations of one interface on the data, so a third needs no
  edit to the code that uses them.

### Debug tools hook in through optional services that release builds never register

A dev tool that must reach into shipped code (record a fight, force a choice, replay input) does so through a narrow
interface the shipped code asks for with `TryGet` and skips when absent; the implementation lives in the dev-tools
assembly, compiled out of release builds. Check the shipped side too: work done for the tool before the service is
asked (a snapshot taken at a fight's start for a later restart) must also be gated, or a release build pays for a
feature it cannot use. A recorder flushes what it records when the thing is used, not when it is chosen, so a choice
backed out of leaves nothing; and a replay matches what it plays back by place and name together, so another build
stops it with a reason instead of playing the wrong thing.

## Performance (global — applies everywhere, always)

- **NEVER** `Find` / `FindObjectOfType` / `FindFirstObjectByType` / `FindGameObjectWithTag` at runtime.
  Wire at Inspector time or `Services.Get<T>()` once in `Awake`.
- **NEVER** `GetComponent` in `Update`, `FixedUpdate`, or any per-frame callback. Cache in `Awake`.
- **NEVER** standard LINQ in hot paths. Use **ZLinq** (`using ZLinq;`) for allocation-free equivalents.
  This rule applies universally — physics, combat, UI, event processing, everything.
- Object pooling for all runtime-spawned GameObjects (projectiles, VFX, UI items).
- `MaterialPropertyBlock` for per-instance material properties — never `renderer.material.SetXxx`.
- UniTask over coroutines. Coroutines only when sequential flow is simpler to read.
- Extensions.Timers for all timer/frequency needs — not per-Update countdown variables.
- LODs on objects visible at distance.

## Third-Party Standing Choices

Decisions that hold across projects. Do not propose the alternative.

- **Pathfinding: A\* Pathfinding Project (Aron Granberg), never Unity NavMesh.** This is permanent
  and applies to every project, not just this one. Do not propose `NavMeshAgent`, `NavMeshSurface`,
  `NavMesh.CalculatePath`, or the `com.unity.ai.navigation` package, and do not reach for the
  Pipeline package's `bake_navmesh*` commands. If a task needs pathfinding, it needs A\*.

## Code Smells

A smell is a sign a design will resist the next change. Each has a standard remedy; the full table,
in this codebase's form, is in [refactoring-ref.md](refactoring-ref.md). Watch for these in particular:

- **Bloaters:** long methods, long parameter lists (more than 3, or a group passed through several
  calls: a `readonly struct` parameter object), data clumps, primitive obsession (`object`, raw ids,
  typed keys), large classes edited for unrelated reasons.
- **Change preventers:** shotgun surgery (one new character, element or resource edits several
  files: move the knowledge to data), divergent change, parallel hierarchies.
- **Dispensables:** dead code, speculative generality (a hook, virtual or parameter nobody calls),
  lazy classes and middle men, narrating comments, duplicates.
- **Couplers:** feature envy, inappropriate intimacy, message chains of three or more owners.
- **Others:** a switch on a kind that new content must edit (a strategy), a query that also mutates
  (split `Preview` from `Apply`), a flag parameter (two methods), null checks repeated for an optional
  behaviour (a no-op default; never for required wiring).

Exempt by design: strategies reading their context, config SOs and event structs as data,
thin facades and adapters, a local exhaustive switch over a closed category.

### Duplication

- **Look before writing a helper**: the shared library first (`u-extensions`), then the project's
  shared assemblies and test support. A copy of a loop, lookup, fake or test kit is the sign to fold it.
- **Fold to the narrowest home that every user can reach**: a generic piece (no game words in it) to
  the shared library; a game-wide one to the project's shared assembly; one feature's to its folder.
  Test fakes and kits go in a test-support assembly every test assembly references, never copied.
- **Same shape, different meaning, stays apart.** Two lookups that look alike but differ in what they
  answer (every match against the first, a living-only filter, a different exception) are not
  duplicates; folding them changes behaviour.
- **One owner for shared wording and formatting**: words on screen, a tool's error answers, the
  rounding of reported numbers.
- **Moving a member to a base class**: once the base implements an interface, a derived class's
  same-named public method no longer implements it (C# maps the interface to the base). Make the
  base member `virtual` and the derived one `override`, and pin it with a test through the interface.
- **A fold changes no behaviour.** Check every key, default, null check and order against the
  original, and say in the commit when a fold also fixes something.

## When to Refactor

- **Before a feature**, when the code's shape makes the feature awkward; **on a bug**, when the bug
  came from the shape; **on review**. Never as a rewrite.
- **Rule of three for structure** (a helper, an abstraction). Hardcoded tuning, typed keys, `object`
  identities and type checks are fixed the first time.
- **A refactor changes no behaviour**, and ships apart from features and balance changes. State the
  invariant, pin it with tests and a before/after snapshot, add the new shape beside the old, migrate
  by script, delete the old. Steps in [refactoring-ref.md](refactoring-ref.md).
- **Serialized shape is data.** Renaming a field, or a `[SerializeReference]` type, namespace or
  assembly, breaks assets silently unless it carries `[FormerlySerializedAs]` / `[MovedFrom]` or a
  migration script, checked by a snapshot diff.

## Editor tooling with Odin installed

- An IMGUI `CustomPropertyDrawer`, open generic types included (`typeof(Option<,,>)`), is used by Odin too, so one drawer
  serves projects with and without Odin. A `CustomEditor` for an open generic type is not: Odin's editor wins; a
  `CustomEditor` for a concrete type does win. Put what must always show (warnings) in the property drawer.
- Odin draws a `[SerializeReference]` field with its own polymorphic field and keeps its own fold state: a concrete
  `CustomEditor` for the owning asset is the way to draw such fields through your drawers.
- `[SubclassPicker]`-style attribute drawers compiled `#if !ODIN_INSPECTOR` never reach fields drawn inside your own
  drawer: draw type menus yourself through an unguarded helper.
- Inside a drawer, `EditorGUI.PropertyField(property, includeChildren: true)` skips the children's own drawers: draw each
  child.
- Prove editor UI by capturing the window's own pixels (here `.claude/scripts/windowcapture.sh`), then a style critic, at
  a wide and a narrow width.

## Design Patterns

For full Unity-specific examples see [patterns-ref.md](patterns-ref.md).

- **Use a pattern only against a problem present today** (a second implementation, a designer
  choice, a real coupling). A pattern for a variation nobody has asked for is speculative generality.
- **Choose by intent:** behaviour that varies → Strategy; things to notify → Observer; modes →
  State; a choice of what to create → Factory; requests to queue, buffer or replay → Command; many
  parts talking → Mediator; trees of rules → Composite; ordered handlers → Chain of Responsibility;
  a library behind our interface → Adapter; layers that wrap a value → Decorator.

**Reach for these first:**
Strategy · Observer · State (PushdownAutomata) · Factory · Command · Mediator · Composite (ICondition)

**Use when the problem fits:**
Chain of Responsibility · Adapter · Template Method · Decorator · Builder · Facade · Flyweight

**Avoid:** Singleton (Service Locator instead) · Heavy DI containers · Visitor (a member on the
declared type or a strategy instead) · ambient static state, except a scoped one that restores itself
(`using` scope) with a test proving it does

## Continuous Improvement

When the user provides new architectural preferences that should apply permanently:
ask "Should I update this skill file for future sessions?" If yes, Read
`${CLAUDE_SKILL_DIR}/SKILL.md`, propose the minimal edit, and apply it with Edit.
