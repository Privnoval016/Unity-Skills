---
description: >
  Writing and reviewing Unity EditMode tests that catch regressions and never fail on a designer's tweak: the six
  patterns for a tuned value, honest reads (ratios, independent evaluators, fixtures that can't be tweaked into a
  false pass), made data and clean-up, render tests by relation, failure messages, and the break and tweak proofs.
when_to_use: >
  Writing or changing a test, reviewing tests, a test failing after an Inspector tweak, a test that passed when the
  code was broken, "how do I test X", deciding what a test should read from an asset and what it should set itself.
allowed-tools: Read Edit Write Bash
---

## Overview

A test exists to catch a regression in code. It must fail when the code is wrong and pass whatever a designer sets in
the Inspector. A test that fails on a tweak is a false alarm; a test that passes on broken code is worse. Both are
bugs in the test.

## The rule: never pin a tunable

A value a designer can change in the Inspector (a power, a cost, a size, a word, an order, a colour) is never a
literal in an expectation. Every test that meets one takes one of six shapes:

| Pattern | When | What it asserts | Why a regression still fails it |
|---|---|---|---|
| **Read and relate** | a shipped asset's value drives an outcome | the outcome equals the rule applied to the value read from the asset (`after == min(cap, before + delta)`) | the code turning the value into the outcome is still checked |
| **Made data** | the test is about a mechanic (stacking, a ramp, a cap, a layout rule) | the mechanic on data the test makes and sets | checked with known numbers |
| **Wiring** | how a shipped asset is hooked up | references, kinds, which resource, which material | unchanged by tuning |
| **Relation** | structure (draw order, bindings, rows) | the rule as a relation: A draws below B; parts don't overlap; each action has a pad and a keyboard binding | the rule is still checked |
| **Rule minimum** | a written rule on a tuned value (a minimum size, a contrast) | kept; the message names the rule and where it is written | unchanged |
| **Gone** | a test that only restates an asset | deleted, naming the test that still covers its rule (or adding one) | the rule's test stays |

Words on screen come from the copy assets: build the expected text through the same copy method the screen uses, and
test the copy's formats once on a made copy (code defaults) so the format itself stays covered.

## Reading honestly

A read value can hide a bug. These keep a read-and-relate test able to fail:

- **Never re-implement the formula.** Check a ratio through the real thing: a reference result divided by its read
  input gives "per unit"; each other result is that times its own read input. `Assume.That(input != reference)` so a
  tweak to equal values can't hide an "input ignored" bug.
- **Never re-implement the code under test inside the test** (a copy of a player's loop, a formula written again): it
  passes whatever the real code does. Drive the real thing, or test the smaller real part it is built from.
- **Evaluate with an independent evaluator.** A curve's points are read raw and evaluated by the engine's own
  `AnimationCurve.Evaluate`, never by the code under test.
- **Check a cost three ways**: the serialized row, what the build makes of it, and the gauge's change after use.
- **Fix the edge cases in the fixture, never leave them to luck**: apply caps (`min(max, start + delta * n)`); give a
  spending fixture a deep pool, full; start a heal low enough that a larger share can't clamp, plus one explicit clamp
  case; handle a count of 1; test both branches of a cap with two fixtures.
- **A fixture that offers a choice asserts which option was taken.** When the test compares two things that both make the
  choice (a forecast and the play it forecasts), an option the code can never reach, or a chooser that always takes the
  first, agrees with itself. Assert the option meant to win was the one used, against a number from outside the comparison.
- **Compare counts with an independent enumeration** (the assets the database lists), never `> 0` or a floor.
- **Read a value from where the code reads it** (the widget's field, the copy, the prefab), not a copy of it.
- **Floats compare within a tolerance**; vectors with `Vector2EqualityComparer` / `Vector3EqualityComparer`.
- **A `Transform` is a collection to NUnit** (it enumerates its children): `Is.EqualTo`, `Is.EquivalentTo`, `Has.Member`
  and `Does.Contain` compare Transforms, or lists of them, by their children, so any two childless ones are "equal" and
  print as `<empty>`: the assert passes whatever each item is, even with the code removed. Compare by reference: one
  Transform `Is.SameAs(x)`, one among several `Has.Some.SameAs(x)`, a list in order through a reference constraint (this
  project: `TheSame.InOrder(a, b)`). A tuple holding Transforms is safe: it compares its items with `Equals`.

## Made data and clean-up

- Make what the test needs (`ScriptableObject.CreateInstance`, `new GameObject`) and destroy all of it in teardown;
  a shared helper that records what was made keeps that one line.
- A copy of a shipped asset (`Object.Instantiate`) with one field set is a fixture: the test owns its values.
- A test never writes a real project file. Scratch files go under a scratch name and are deleted in setup and teardown;
  a test that writes asserts every real file it could touch is unchanged. (A test that rewrote the real pages once
  made the next test compare them against themselves.)
- Never leave global state behind: services registered, static flags, globals set, Play Mode entered. Restore in a
  `finally` or teardown.

## Content guards

A test that guards shipped content (every member has falls, every action a targeting row) demands what the code really
needs, no more: a slot the code falls back from is optional, and the guard, the field's tooltip and the guide say the same
thing. A guard stricter than the code is a false alarm a designer meets with no hint.

Where the Inspector already warns of a rule, the guard runs that same validator over every shipped asset and expects no
finding, instead of writing the rule a second time: the designer and the test then can't disagree. Two things to check when
a rule moves there: each half of the old assertion still has something that fails (a warning raised only when some row
attacks says nothing of an asset whose rows never do), and a finding that means "this could not be checked" is let through
only for the assets it is true of, never for all.

A guard reads the same list the real thing uses, never a near copy of it: a warm-up guard that read the project's build
scenes while the build that records the warm-up played another scene passed on every shader that scene added.

A guard that finds a shape by a heuristic (a thin bar at a left edge, a colour too close to another) passes as well when
its predicate is wrong as when the content is clean. Pull the predicate into a helper and give it a positive control: made
data that must be flagged, and a near miss that must not; then the empty list of findings means something.

A preview made in parts (an action's own effects, then what answers its use) carries every projected state from one
part into the next, each gauge and each row the earlier part changed; a later part that projects afresh from the live
state shows its own change and drops the earlier one. Test the combined preview against the real use.

Two shipped values that must fit each other (a distance asked for and a clearance demanded, a cost and the pool that
pays it) need one test on the shipped pair, by relation: made data picks numbers that happen to fit, so every unit test
passes while the shipped pair can never work.

## Asserting what ran

- An assert inside a callback proves nothing if the callback never runs: count the calls and assert the count.
- A loop over found things asserts it found some, against an independent count, or the loop can be empty.
- A value the code sets that the asset already holds proves nothing (a prefab saved with the theme's colour on it):
  set it to something else first, then run the code and assert. A break proof is what shows it.
- A test of "it fails cleanly" asserts the failure's message, not only that something threw.
- Seeking a tween sequence in one jump runs every child to the target time before its callbacks fire, so what a
  callback reads mid-sequence (a value copied, a state checked) looks finished. A test of what a callback sees steps the
  clock forward in small increments, as play does.
- A precondition ("so the case goes untested") must describe a state the code really passes through on that path. A
  state entered and left within one synchronous call is never observed (an action queued while a choice is open may
  start at once, so it is never seen waiting). When a precondition fails, read the path before calling the code wrong.

## Render tests

- Draw a material the test makes and sets, never a shipped one, unless the test is about the shipped one's wiring.
- Assert relations in pixels with a tolerance: width shrinks as distance doubles; the lit side is the light tone; the
  boundary is no wider than the softness. A stored reference image is a fixture only when the made material carries
  every value it renders with.
- For a fade or reveal, render N steps and assert covered pixels never decrease and each step's covered set contains
  the last (no pixel flickers off).
- Graphics devices: a headless run started with `-nographics` can't make render textures; run such suites with
  graphics.
- A test camera draws into a render target the test makes (`camera.targetTexture`), never the back buffer: a headless
  Editor has no window, and a pipeline pass that blends into the camera's own attachments fails or reads garbage
  there while it passes in the live Editor. Set each global a shader reads with the type it declares
  (`SetGlobalFloat` for a float): a vector set under a float's name passes on one graphics API and not another.
- A test that passes here and fails only in CI is first suspected of the difference between them (no window, another
  graphics API, a fresh Library), and rerun there before it is believed fixed.

- `UniTask.AsTask()` turns a cancellation into a faulted task, never a canceled one: a test of "it was cut" awaits and
  catches `OperationCanceledException`, never reads `IsCanceled` (four tests read it and could never pass).
- In Edit Mode, `DestroyImmediate` does not run a plain MonoBehaviour's `OnDestroy`, so tweens and subscriptions it would
  stop keep running past the test and throw on destroyed objects: stop them in teardown (`Tween.StopAll()`) before
  destroying what the test made.

## Failure messages

Name the asset, the row or field, and the rule in words, with the values read:
`Tiger's Eye: damage row 1, power 1.15 read: the reference × 1.15 = 1,150 expected, dealt 1,000`. A helper that can't
find a row fails naming the asset and the row kind.

## Proving a test

- **The break proof**: break the code the test covers (ignore an input, drop a line, off-by-one a clamp), run, see it
  fail, undo. A test that passes a break is vacuous: fix it before trusting it. A proof counts only if the test passed
  before the break: one that already fails (a fixture missing what it reads) "catches" every break and proves nothing,
  so run it unbroken first.
  An `Assume` is not a pass: an Assume that fails makes the test inconclusive, which a test run counts as not failed, so a
  test whose fixture already breaks its Assume "passes" every break. Assume only what a designer's tweak could change;
  assert what the fixture itself sets up (a fresh meter already holding a value made a forget test inconclusive in both
  runs, and the proof read as a miss). An `Assume` the break can trip makes the test inconclusive, not failed, so the proof
  misses: assert what the code must hold, and keep `Assume` for what only the fixture decides.
  A run that reports no failures counts an inconclusive test as fine: a new test's first run must show it passed (read
  the results, not only the failure count). An Assume on made data hid a test that never ran its check until the Assume
  became an Assert.
- **Break what the test claims.** A break the rule allows proves nothing: a placement test that holds a hand on a surface
  passes when the object slides along that surface, so move it off the contact. A miss is first suspected of the break.
- **Which tests get one** (targeted, not every test): a proof costs a compile and a run, and the hollow tests it finds
  share a few shapes, so prove those shapes and skip the rest:
  - a test whose expected value is worked out through the code under test or code it shares (a reference rendered
    or computed by the same path, a "nothing changed" against a baseline made the same way);
  - a test that can't tell its inputs apart (two flags set together, symmetric values, one case standing for many);
  - a fixture left at its defaults whose own limits turn a wrong value into the right one (a range of 1 to 1 clamps every distance to 1);
  - a rule about several things checked on one of them, when another is the one that forces it;
  - comparisons of renders, frames or pixels, and checks of source text;
  - anything read indirectly: globals, events, callbacks, reflection, a pooled or reused object's state;
  - one proof per new test file or suite, so its wiring (the fixture, the filter) is shown to run.

  Skip a direct assert on a value the test sets itself and reads straight back. When a proof misses, fix the test and
  look for its siblings of the same shape.
- **The tweak proof**: change the tuned values it reads, up and down and to the edges, run, see it pass, restore. A
  test that fails a tweak pins a tunable. Check the tweak really applied (count what changed) and that nothing it
  touched in memory survives the restore.

## The reviewer's question

For each test: "If a designer changed any value in the Inspector, would this fail? If someone broke the code it
covers, would this fail?" The answers must be no and yes.

## This project (Chains of Contract)

- **The kits and helpers** are indexed in the `coc-reuse` skill's Tests table (`Made`, `TestReflection`,
  `ActionRows`, `ShippedAssets`, `PrefabChecks`, `PartyKit`, `TreeTeaching`, `SavedGameFixtures`, ...). Check it before
  writing a helper. `TestReflection` is fine in tests; the type-check guard skips test code.
- **A warning, error or reported exception a test provokes on purpose** (`Warning`, `Error`, `Exception`) is expected with `Extensions.Testing`'s `ExpectedLogs` scope, never `LogAssert.Expect`: the scope swallows only the expected message (so the Console stays clean, his N430), passes everything else on, and fails the test if the message never came.
- **Running**: `.claude/scripts/utest.sh <name> [assembly]`. A filter is a name, never a pattern
  (`utest.sh Game.Party.Tests assembly` for one assembly). Run the assemblies a change touches; CI runs every test on
  every commit (`.claude/scripts/ci/ci-status.sh -v`).
- **The break proof**: `.claude/scripts/breakproof.py <proofs.py>` (a list of file, text to break, its replacement,
  the suite, the test expected to fail); targeted as above (Pranav, 2026-11-19: about one proof in eight found a hollow
  test, every one of the shapes listed); run in the background, taking the to-do's Downtime queue meanwhile. A proof
  edits code in place while it runs, so a reviewer or audit reads the **staged** copies (`git diff --cached`,
  `git show :<path>`), which a proof never touches: the two run side by side, and the reviewer never reports a proof's
  deliberate break as a bug. Stage the change before asking for the review.
- **The tweak proof**: `TWEAKS="tweaktunables.cs tweaklayout.cs" .claude/scripts/tweakproof.sh "<Assembly> assembly"`
  (`KEEP=<folder>` keeps each run's results). It restores only the assets it tweaked.
- **Save fixtures**: the recording holds what tuned content can't move; party, quests and bonds are relations to the
  save (`Assets/Game/Session/Tests/Saves/Fixtures/README.md`).
- **The rule's home**: `Design/project/engineering-rules.md`, "A test never pins a value that can be tuned by hand".
