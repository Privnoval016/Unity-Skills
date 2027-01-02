---
description: >
  How to drive the live Unity Editor through the Unity CLI (`unity` on PATH) and the
  `com.unity.pipeline` package — scene/prefab/ScriptableObject inspection and editing, screenshots
  of the Game and Scene view, console and compile status, tests, semantic scene diffs, and
  project-specific `[CliCommand]` verbs. Replaces the old MCP-server workflow. Carries the session
  gate, the approval model, and the guarded Play Mode loop.
when_to_use: >
  Any task touching the actual Unity Editor — inspecting or wiring scene objects, editing prefabs or
  SO assets, checking why a serialized field looks wrong, seeing what the UI actually renders,
  reading the console, running tests, diffing a .unity or .prefab file, or verifying that a change
  compiled. Not for writing .cs files (plain Read/Edit) and not for real play-testing (still the
  user's job — see Hard Rules).
allowed-tools: Read Grep Bash AskUserQuestion
---

## Overview

The Unity CLI is a standalone binary (`unity`) that drives the running Editor through the
`com.unity.pipeline` package — a localhost-only HTTP server the Editor hosts. It replaces the
Coplay/UnityMCP server entirely. Bash calls, no MCP server: an MCP server pays for its tool schemas
on every request whether or not the Editor gets touched, and Unity's own migration guidance is that
the CLI costs fewer tokens for the same work.

The catalog is **self-describing**. `unity command` with no argument lists what this Editor actually
exposes, so ask the tool rather than trusting a written list. [commands-ref.md](commands-ref.md)
groups the catalog and records the pitfalls carried over from the MCP era;
[recipes-ref.md](recipes-ref.md) has the loops worth running verbatim.

Vendored reference: `../../vendor/unity/unity-cli/` (Unity's own CLI skill, 9 reference files).
Verified against CLI `1.0.0-beta.8` and `com.unity.pipeline` `0.7.0-exp.1`. Both are pre-release —
if a command's shape disagrees with what is written here, the live catalog wins.

## Session Gate

**Before the first *mutating* Editor command in a session, ask once via `AskUserQuestion` whether to
drive the Editor live.** Carry that answer for the rest of the session; don't re-ask per command.
Reads never need the gate.

The `SessionStart` hook injects `unity status` and `unity pipeline editors` output, so the Editor's
state is already known before asking. If no Editor is connected, say so rather than asking a
question whose answer can't be acted on.

## Hard Rules

1. **Inspect freely, no approval needed.** `unity status`, `unity command` (listing), `find_gameobjects`,
   `get_scene_hierarchy`, `get_component_properties`, `get_serialized_fields`, console reads,
   `capture_*`, `unity vcs diff`/`status`/`affected`, `unity test`. None of these change state.
2. **Preview before mutating.** Any command exposing `dry_run` runs with `dry_run: true` first, and
   **the returned preview is what gets shown for approval** — not a description written from memory.
   Then one approval covers the whole batch. Re-ask if the batch changes mid-flight.
3. **Commands without a `dry_run` gate** (most `set_*`, `create_*`) get the batch described in full
   before running: which objects, which fields, old value → new value.
4. **Use `batch` for multi-step mutation**, not a sequence of individual calls. It is transactional,
   collapses to one Undo step, reverts everything if any op fails, and takes `dry_run` for the whole
   set. 30 of the 151 commands require `confirm: true`; 43 accept `dry_run`.
5. **Report by name, never by instance ID.** Every user-facing sentence uses the GameObject name and
   hierarchy path, or the asset path — "set `ActionQueueHUD/Panel`'s `AnimatedPanel.content` to
   `Panel` (was `None`)", never `set_property(target=-235870, …)`. IDs are fine as tool arguments.
6. **Re-read after every write that matters.** A success return has previously come back on a no-op.
   Confirm the value actually landed before reporting it.
7. **Play Mode is guarded, not free.** See below. Real play-testing stays the user's job.
8. **Never `--force` a package or settings change** the user hasn't asked for. Asset, settings and
   UPM writes bypass Unity's Undo and are permanent; only scene/object edits are undoable.

## Guarded Play Mode

The old rule banned Play Mode outright after an incident where the Editor both froze while unfocused
*and* error-looped with NullReferenceExceptions. `set_autotick` fixes the first. **Nothing fixes the
second**, so this loop is built to detect and abort rather than to trust:

1. `console_status` — snapshot `groundTruth.consoleErrors`. **Do not require zero.** This project
   carries a benign pre-existing error (Odin's `ProjectWatcher` against Unity 6000.5), so a
   zero-errors precondition blocks Play Mode forever. Abort only if the count *rises*.
2. `editor_focus`. **Play Mode only advances with OS focus.** `set_autotick` keeps the *Editor*
   ticking but was verified (2026-09-23) *not* to advance the Play Mode player loop: `frameCount`
   stayed at 2 for six seconds until `editor_focus`. Focusing takes focus from the user's terminal;
   say so when you do it.
3. `editor_play`, then poll `editor_status` against a declared wall-clock timeout.
4. **Abort on any of:** timeout reached, frame count not advancing between polls, or the error count
   rising above the snapshot. Abort means `editor_stop` immediately, then the console tail to the user.
   Prefer `wait_for` with `on_met.capture` over a manual poll loop — it fires in the same editor frame
   the condition first holds, so the capture is of the exact moment.
5. On success: capture, then `editor_stop`. Always leave the Editor out of Play Mode.

Never simulate input, never drive a gameplay sequence longer than the declared timeout, and never
leave Play Mode running at the end of a turn. Anything needing real play-testing is the user's.

**Run the loop with [scripts/guarded-capture.sh](scripts/guarded-capture.sh)** rather than by hand:
`guarded-capture.sh Temp/shot.png <wait-seconds> [setup command]`. It implements every guard above,
captures through `ScreenCapture.CaptureScreenshot` into gitignored `Temp/` (overlay UI included, and
no megabyte of base64 dumped into context), and always stops Play Mode.

**Modal dialogs block everything.** A native dialog (for example Cinemachine's "Save changes made in
Play Mode") holds the main thread; every main-thread command then times out, including
`editor_status`. If commands start timing out right after `editor_stop`, suspect a dialog and ask
the user to dismiss it. Cinemachine's Save During Play is a per-machine EditorPref
(`SaveDuringPlay_Enabled`); keep it off, because it also writes runtime camera changes back into the
scene.

**Why Play Mode is unavoidable for UI work:** neither `capture_game_view --source camera` nor
`screenshot --view game` includes Screen Space - Overlay UI in Edit mode — verified empirically on
Playground, both returned the 3D scene with no HUD at all. `capture_game_view --source screen` does
include overlay canvases and requires Play Mode. World Space canvases capture fine in Edit mode.
Check the canvas's `RenderMode` before deciding which path a task needs.

**A flow's C# steps are statements.** `probe:`, `expect:` and `wait:` run as a method body, so each needs
`return ...;` (`probe:return 1;`, `expect:30:return director.IsFighting;`): a bare expression fails to compile and
reads as "not met". A flow prints at most one line per answer and cuts long ones; a verb whose answer runs long should
write it to a file under `Temp/` (an `--out` argument) and the flow reads the file. Main-thread timeouts while a scene
reloads (a restart) are the pipeline waiting, not the game.

**Where captures go.** Use `screenshot --output <path>` when you want a file: its path is
project-root-relative or absolute and defaults to `Temp/pipeline-screenshots/`, which is gitignored
and outside `Assets/`. **`capture_*`'s `save_path` is Assets-relative**, so it writes into the project,
Unity imports it, and a `.meta` appears — use `capture_*` without `save_path` (inline base64) instead.

## Project Commands

Projects register their own verbs with `[CliCommand]` on a static method. They are auto-discovered
via `TypeCache` and appear in `unity command` after a recompile. Four rules keep them alive:

- **Discover, don't hardcode.** Before building Editor work out of primitives, run
  `unity command --tag <project-tag> --format json`. The registry is the catalog; a hand-written list
  drifts the first time a command is renamed.
- **Tag everything.** `Tags = new[] { "<project>/<area>" }` so one filter finds the whole set.
- **Prefer the project verb** over reassembling the same primitive sequence. The verb already encodes
  the right ordering and cleanup.
- **Promote on repetition.** When a primitive sequence runs a third time, or a plan step names a
  sequence with no verb, stop and propose a new `[CliCommand]`. This is what makes the set compound
  instead of freezing at whatever shipped first.
- **One answer shape.** Every verb fails the same way and rounds its numbers the same way, through
  one helper (here `CocAnswers`: `Playing`, `NotPlaying`, `Failed(error)`, `Round(value, digits)`).
  Never write the failure object or the rounding by hand in a verb.

### This project's verbs, and when to reach for each

Discover with `unity command --tag coc --format json`. Never assume this table is current.

| Verb | Reach for it when | Skill that expects it |
|---|---|---|
| `coc_missing_refs` | Anything is "not showing up", wired wrong, or a NullReference appears. Scans open scenes for null object-reference fields. `--filter <TypeName>` narrows it | `u-review`, `u-plan` |
| `coc_asset_audit` | Before trusting any ScriptableObject-driven feature, and after making assets from a script (it names any the asset catalog lacks). `--type ActionDefinitionSO` etc., or omit for everything under Game/Players/Battle | `u-review` |
| `coc_validate_actors` | Combat or party work — checks identity fields and gauge maxima on every `CombatActorDefinition` | `u-review` |
| `coc_hud_report` | Any UI task. Canvas render modes (tells you whether Play Mode is needed to capture), scaler config, navigation coverage | `u-ui/design-ref.md` |
| `coc_battle_debug` | Play Mode: starting a fight without playing. `--start neutral\|first\|caught` starts one the way F5–F7 do; `--start join` sends the nearest outside hostile into the fight under way; `--start copy` brings a copy of the fight's first foe in beside it at once (never saved; for films of three or five foes) | `u-plan` |
| `coc_battle_probe` | Play Mode: "what state is the fight in?" Context, roster (positions, bounds, gauges), boundary, live camera and every rig's priority, blend, time scale, HUD beats seen | `u-review` |
| `coc_battle_capture` | Play Mode: a probe JSON (and, unless `--shots false`, a Game view frame) per frame under `Temp/`, optionally starting a fight first. Frames at 4K slow the game; use `--shots false` when timing matters | `u-ui/design-ref.md` |
| `coc_aim_at` | Play Mode, an aim screen open (ground, line or cone): puts its point at `--actor`'s feet (an object name) or at `--x`/`--z`, kept in range as the stick keeps it; `coc_input --event ConfirmPressed` then uses it. How a flow aims an area technique without the stick | `u-review` |
| `coc_session_probe` | Play Mode: what the game session holds: quests and steps, set flags, everything unlocked, play time, the last save or load. `coc_session_new`, `coc_session_save --slot`, `coc_session_load --slot`, `coc_session_autosave`, `coc_session_delete --slot` (test slots, 20 and up) and `coc_session_list` (`--check true` reads each save as the Save screen does) act on it (saves and loads finish in the background; probe again); `coc_session_fingerprint --out Temp/...` writes its state as comparable text | `u-review` |
| `coc_compendium_probe` | Play Mode: what the party knows of each foe met (the intel rule: beaten, the elements found, the places met at, how many things learned), and each revealed Compendium tab's rows with their new marks | `u-review` |
| `coc_settings_probe` | Play Mode: each player setting's applied value (and whether it counts), and what the settings drive right now: each look camera's gains, the rumble strength, whether shakes are stilled, the world camera's brightness gamma, window, size, VSync, frame rate cap, quality level | `u-review` |
| `coc_settings_set --setting --value` | Play Mode: applies one setting as the Settings screen's Apply would (saved, readers told); the setting by label or asset name, any case, `_` for a space; a number, on/off, or an option's key. Writes the real settings file: delete `settings/` after | `u-review` |
| `coc_game_view` | The size the Game view renders at; `--width --height` sets it. Captures render at 4K, and play left at 4K is GPU-bound and spiky: `.claude/scripts/gameview.sh capture` / `play` switch and restore, and a turn-end hook refuses to finish with it left at a capture size | `u-review` |
| `coc_build_savecheck` | Edit Mode: builds the save check's development macOS build (`--il2cpp true` as the game ships); `.claude/scripts/buildcheck.sh` builds and runs it. Slow: minutes, and the Editor is held while it builds | `u-review` |
| `coc_sky_use` | Play Mode: puts the world under a sky preset (`--preset Night`; `none` for the applier off) until Play Mode ends, to judge an effect or a body in another light: a film recipe's `SETUP` can call it | `u-vfx` |
| `coc_theme_report` | Any visual work. Resolves `ThemeConfig` tokens, fonts and timings to concrete values so you can see what the theme actually says | `u-ui/design-ref.md` |
| `coc_shader_users` | Before changing any shader or shader include. `--shader "Chains/UI/Brush Stroke"` (or a `.shader` / `.hlsl` path) lists its materials, the scenes, prefabs and assets using them, and code naming it; for an include, every shader including it | `u-review` |
| `coc_trace_merge` | After a recording build quits (`tracebuild.sh` calls it). `--from <file>.graphicsstate` `--replace true` (optional): merges the recording into `Assets/Settings/WarmUp/<API>.graphicsstate`, lists a new trace in `Resources/ShaderWarmUp`, writes the trace's shape beside it | `u-review` |
| `coc_look_capture` | Before and after a shading change. `--prefab` (a character's actor prefab) `--out Temp/...png` `--tier Medium\|High` `--pose <clip>` `--swap from.mat=to.mat;...` (drawn on the stage only): one sheet, rows close / 3 m / 6 m, columns lit side / back light, rendered offscreen under that quality level (put back after) | `u-review` |
| `coc_window_capture` | An Editor window's own pixels (never the screen) for editor UI work: `--out Temp/...png` and `--asset <path>` (its floating property window) or `--window <Full.Type.Name>`, `--width --height`. Answers at once; the window paints only while the Editor is in front, so use `.claude/scripts/windowcapture.sh`, which brings it forward briefly and waits for the file | `u-ui` |
| `coc_gauge_set` | Play Mode, in a fight: sets one fighter's gauge to a share of its maximum, to look at a HUD state (a ready Ultimate, low Health, Shatter) without playing up to it | `u-ui/design-ref.md` |
| `coc_status_give` | Play Mode, in a fight: gives one fighter a status as if another applied it (a foe holding Byakuza's Prey), to film or look at what reads it (`--every true`: every fighter of that name, both dummies; `--which 1`: the second of that name, the other dummy); what a turn may use is fixed as it starts, so give it before the turn | `.claude/scripts/README.md` (filmseq `SETUP`) |
| `coc_tokens_add` | Play Mode, in a fight: adds `--count` tokens of a kind (part of a Token Kind asset's name) to the fighter's row holding it, the oldest pushed out past its capacity, to film a recipe form (All That Flows' recipe: three `Note_High`, two `Note_Low`); set before the turn | `Design/combat/technique-workflow.md` (filming a recipe form) |
| `coc_form_stage` | Play Mode, in a fight: makes a technique's form hold for a fighter as the game would (`--technique` part of its asset's name, `--form` its place in the Forms from 1; a held recipe's tokens added), so the next use is that form; fails saying why for a condition that can't be staged. Film recipes call it through `FORM=` | `Design/combat/technique-workflow.md` (filming a recipe form) |
| `coc_status_remove` | Play Mode, in a fight: takes every stack of a status off one fighter and says whether it held one (`held`): a film that needs a fighter without a status the save carried, or a quick check of what a fighter holds |
| `coc_fighter_place` | Play Mode, in a fight: moves a fighter's body to `--x/--z` or midway `--between "A,B"` (a foe between a Joint's pair); like a status, a turn reads it from its start, so place before the turn, and hold foes that would walk off (Shattered via `coc_status_give --every`) | this table |
| `coc_joint_status` | Play Mode, in a fight: each roster Joint whose pair is fighting, per presser whether its rules hold now and which fail (own slip words shown); not its cooldown. Read it before pressing a Joint: `event:SelectJointAttackPressed`, `cmd:coc_technique_pick --name <word>`, `event:ConfirmPressed` | this table |
| `coc_party_trade` | Play Mode: trades two party members' places (`--member Yukihime --with Benten`), a lock refusing, so one in reserve fights the next fight | this table |
| `coc_field_place` / `coc_field_clear` | Play Mode, in a fight: puts a field down drawn in a Field Look (`--look`, `--owner`, `--radius`, `--follow`, `--x`/`--z`; or `--field <asset>` for a Field Definition as authored, so rows reading its kind find it; `--ink #RRGGBB` and `--border #RRGGBB` for a mock-up of a fighter not in the fight) on the fight's own context, to see or capture a look without playing up to it; clear takes every field up, each drying away | `u-review` |
| `coc_fight_seed` | Play Mode: how fights are seeded (lock, fixed number, last seed), after setting `--lock true\|false` or `--fixed <number>\|none`; applies from the next fight | `Assets/Game/Encounter/Replay/README.md` |
| `coc_fight_restart` / `coc_fight_opening` | Play Mode: starts a restart of the last fight (`--fresh true` for a new seed; answers at once); the last opening as text and how the last restart ended (`lastRestart`: under way, restarted, or why not). Wait for `restarted`, then `coc_battle_probe` | `Assets/Game/Encounter/Replay/README.md` |
| `coc_fight_tape` / `coc_fight_replay` | Play Mode: the last fight's tape (every action, pick and aim; `--out <file under Temp/>` writes it whole with every checkpoint; playflow cuts long lines, so read the file) and how a playback went; play the last fight back into it restarted (answers at once; read `coc_fight_tape`'s `playback`: finished, approximate from a Live Action window, or where it stopped) | `Assets/Game/DevTools/FightReplay/README.md` |
| `coc_situation_save` / `coc_situation_load` / `coc_situation_list` | Play Mode: save the last fight as far as it has gone (`--name`, letters, digits, spaces, `-`, `_`; F12 saves one named by the time); load one (its fight restarted and played back to where it was saved; answers at once, read `coc_fight_opening`'s `lastRestart` and `coc_fight_tape`'s `playback`); list them and their folder (`Situations/` at the project root, git-ignored) | `Assets/Game/DevTools/FightReplay/README.md` |
| `coc_foe_bring` | Play Mode, outside a fight: stands `--count` of a foe's prefab (`--prefab <name>`) `--ahead` metres before the player, never saved, the scene untouched; `--alone true` takes the other foes out of the world; `--boss <bars>` (`--carries false`) and `--checkpoints 50,20` set its Health up. Then `coc_battle_debug --start neutral` | `Design/combat/combat-flow.md` |
| `coc_practice_dummies` | Play Mode, before a fight: stands the two practice dummies before the party, never saved, and takes every other foe out of the world until Play Mode ends: for a film, check or measurement that needs bodies which hardly act (the Technique Player does it by itself) | `Design/combat/combat-flow.md` |
| `coc_balance_run` | Edit Mode: plays a Balance Scenario's fights (`--scenario <asset name>`) with no scene, by every policy or the one `--policy` names, and writes the report to `--out` (under `Temp/`); `--fights`, `--seed`, and for one run only `--guard`, `--parry` (shares, 0 to 1) and `--live` (Live Action for both sides, 1 or 0). Answers at once: wait for the file, which starts with FAILED if the run broke | `Assets/Editor/Balance/README.md` |
| `coc_foe_options` / `coc_foe_force` / `coc_foe_clear` / `coc_foe_bench` | Play Mode, in a fight: what `--actor <foe>` can be ordered (its moves with what each needs, techniques others have, its Live Action strings) and its standing order; order its next turn (`--name`, `--target`, `--string <part or all of a string's name, _ for a space>` for the string its window plays, `--x --z` for a point, `--repeat true`, `--fill false` to leave its resources; a move it lacks is given for that fight, usable only while ordered); clear one or every order; show the panel (Tools/Chains/Foe Orders). Read what it did with `coc_mind_decisions` | `Assets/Game/DevTools/FoeOrders/README.md` |
| `coc_mind_decisions` | Play Mode: a foe's (or a summon's) recent decisions as text, as the Decisions Window shows them: `--fighter <name>` (each candidate's tier, weight, odds and reason, the seed line) | `Assets/Editor/Pipeline/Commands/CocMindCommands.cs` |
| `coc_ultimate_fire` | Play Mode, in a fight: `--actor Byakuza` presses the Ultimate card the fight gives that fighter (card order is not party order: never press `UltimateNPressed` by a guessed number). `ok:false` with the reason if they have no card or it would not fire; use it as a `must:` step | `u-review` |
| `coc_vfx_play` | Play Mode: one effect on its own, to see and tune it: `--effect <asset name>` (an effect or variant), or `--set <name>` with `--moment <name>` or `--cue HitHeavy`; on `--actor` (with `--socket`), `--ahead <m>` in front of the camera, or at `--x/--y/--z`; facing across the screen unless `--from` names where the blow came from; `--times 0,0.1,0.3` captures the Game view at 4K into `--out` (under `Temp/`), stepping game time 1/60 s a frame, then puts the size back; `--backdrop ink` or `paper` puts a plain ground 1.5 m behind it for the captures; `--look <name>` plays it in a look (a character's pink) | `u-vfx` |
| `coc_world_film` | Play Mode: the world filmed from a World Film Views view (`--view`: Wide, GrassHeight, TowardTheSun, or Fight for the game's own camera) under a sky preset (`--preset Day`, `none` for the applier off), `--seconds` at `--fps` as 4K frames `frame_0000.png` on into `--out` (under `Temp/`); answers at once, writes `done.txt` when the last is on disk and puts camera, sky and HUD back. Through `worldfilm.sh`, which encodes the MP4s | `.claude/scripts/README.md` |
| `coc_world_views` | Edit Mode: writes the World Film Views asset's fixed views to `--out` (a file under `Temp/`), one a line, as the build's ambience cost check reads them (`ambiencecost.sh` calls it) | `.claude/scripts/README.md` |
| `coc_film_camera` | Play Mode, in a fight: holds the main camera still off the line from `--from` to `--to` (`--along`, `--right`, `--up` metres; `--lookshare`, `--lookup`, `--fov`), a sequence's own shots never shown, until `--release true`; stand it before the move, then record | `Marketing/Tools/README.md` |
| `coc_film_guard` | Play Mode, in a fight, before a foe's turn: presses the Guard button over its next technique so each blow is met as asked, `--answers guard,guard,parry` (`open` for none; the last meets the rest), `--parryshare`; `--off true` lets go. Not for a Live Action string | `Marketing/Tools/README.md` |
| `coc_serpent_chain` | Play Mode: a summon's chain body drawn as its solved points, beads on a line, its meshes hidden, until `--show false` | `Marketing/Tools/README.md` |
| `coc_record_start` / `coc_record_stop` | Play Mode: footage for a video, never a quick look (stills and `filmseq.sh` for that): Unity's Recorder writes the Game view to an MP4 at a steady rate, however long a frame takes; menus and the HUD keep step with it, and `realPerFilmSecond` on stopping says how long a second of film took to make (`--out` under `Marketing/Media/` or `Temp/`, `--width --height`, 16:9 only (a vertical post is cropped or fitted in the edit), `--fps`, `--limit` seconds, `--hud all\|world\|none` (world: name plates and damage numbers); fighters' names hidden unless `--names true`; the Game view's size and the HUD go back after; wait on `CocRecordCommands.IsRecording`, then `coc_record_stop` answers with the file) | `Marketing/Tools/README.md` |
| `coc_sockets_map` | Edit Mode: writes an actor prefab's Character Sockets from a Socket Set: `--actor Byakuza` (a name, or the prefab path) `--set Assets/Battle/Sockets/<set>.asset`. Bones come from the humanoid Animator; a row with an offset makes a `Socket_<name>` child of its bone. Rerunnable; saves the prefab; answers `{ok, actor, mapped, missing}` | `coc-reuse` |
| `coc_socket_point` | Edit Mode: a weapon's working point on an actor prefab: `--actor` `--socket <asset name>` `--under <child path or name>` `--place Tip\|Hilt\|Centre\|Itself` (the longest axis of the meshes under it; Tip is the end farther from the actor's root; Itself maps the bone `--under` names, no mesh needed). Makes or moves `Socket_<name>` there and maps it; rerunnable; saves the prefab | `coc-reuse` |
| `coc_vfx_bake` | Outside Play Mode: bakes effect mesh recipes into their meshes (`--recipe <part of a name>`, empty for all); `--check true` only reports which are out of date or missing | `u-vfx` |
| `coc_serpent_move` | Play Mode, in a fight: plays a Serpent Move on a summon's chain body (Orochi): `--move <asset name>` toward `--target` (an object; empty: the nearest standing foe), `--neck` for a head move, `--summon` for the body; `--times 0,0.3` captures the Game view at 4K into `--out` (under `Temp/`), stepping game time 1/60 s a frame; answers with the move's contact seconds, to capture at the blow. Outside Play Mode the move's own Inspector previews it | `u-review` |
| `coc_technique_player` | Edit Mode: enters Play Mode on the Technique Player with its cursor on `--technique` (every technique, Ultimate and Joint Attack on one picker). Drops unsaved scene changes, no dialog | `u-review` |
| `coc_technique_pick` | Play Mode, the technique list open: moves its cursor to `--name`, so `ConfirmPressed` chooses it | `u-review` |
| `coc_technique_use` | Play Mode, in a fight: the fighter `--actor` uses their action `--name` at once, ahead of the turn order (as an Ultimate is), no menus and no other turns; its target screen then opens as usual; ok false with why if they can't use it now | `filmseq.sh` `DIRECT=1` |
| `coc_fight_mark` / `coc_fight_return` | Play Mode, in a fight: remember where every fighter stands and faces; put them all back there (several films in one fight, each from the same places) | `filmbatch.sh` |
| `coc_sequence_build` | Edit Mode: lays every Sequence Plan matching `--filter` out again as its sequence, each blow on its clip's measured hit (a plan marked Tailored By Hand is left alone) | `u-review` |
| `coc_sequence_timeline` | Edit Mode: the sequence scripts in `Design/combat/sequences` against each action's asset and built sequence (contract and built blocks); `--write` rewrites the stale ones; lists actions with no script | `u-review` |
| `coc_sequence_hits` | Edit Mode: each plan's hits against their contacts: a cut's as its built sequence plays (the blade followed against the target), anything else's as measured in the clip; OFF, SHORT (a swing that never touches) and PROBLEM lines, with counts | `u-review` |
| `coc_sequence_probe` | Play Mode: whether a sequence is playing, its time and length, its stage marks, where the caster and first target are, the time scale | `u-review` |
| `coc_sequence_render` / `coc_sequence_sheet` | Edit Mode: a sequence's own camera rendered at chosen times (`Temp/shots/<name>_<time>.png`), or at even moments tiled into one sheet (`--tail 0.5` past its end, as a film spreads its frames, and the film's `--distance`: its frames then fall at a film's moments; no effects, world look or HUD: for framing rounds) | `u-ui/design-ref.md`, `coc-sequence-review` |
| `coc_sequence_frames` | Edit Mode: at each of `--distances` and each target size in `--sizes` (default 1; 2 a foe twice as tall, its shots fitting it as in a fight), checks each beat's target is inside the live shot, no body in a shot is cut off at the frame's edge, and neither the user nor the target is mostly hidden behind the other (each beat, each shot's start, middle and end); lists each miss once with its distances | `u-review` |
| `coc_sequence_pops` | Edit Mode: plays each sequence offscreen on its stand-ins and lists each pop, a frame where a body's pose jumps far more than the frames either side (`--least`, `--over`) | `u-review` |
| `coc_sequence_motion` | Edit Mode: plays each sequence offscreen on its stand-ins and lists where a body stops looking alive: a pose held still (`--held` seconds; whether its feet are off the ground) and a flight leaving a hand or blade off its swing (`--off`) | `u-review`, `coc-sequence-review` |
| `coc_clip_import` / `coc_clip_catalog` | Edit Mode: brings in the clips a character's clip plan lists; renders a pack folder's clips on a character into contact strips and a manifest | `u-anim` |
| `coc_liveaction_build` | Edit Mode: builds each character's Live Action (attacks, combo tree, reactions, wiring, hit and combo events from the measured motion) from their Live Action plan | `u-anim` |
| `coc_attack_frames` / `coc_hitbox_report` | Edit Mode: renders an attack's clips at its hit events; samples an attack's hitboxes and reports each window against the swing's fastest point | `u-anim` |
| `coc_attack_test` / `coc_attack_result` | Play Mode: stands a target before a character, presses an attack (or plays `--sequence`) and records every hit; the result reads what landed and how each hit felt, frame by frame | `u-review` |
| `coc_perf_start` / `coc_perf_mark` / `coc_perf_result` | Play Mode: records every frame's length, allocation and engine markers; marks what was just done; reads the median, percentiles and worst frames. Through `perfrun.sh` / `perfhold.sh`, never an eval | `u-review` |
| `coc_perf_stalls` | Play Mode: names the managed methods behind a macOS `sample` capture's compiler stalls (`Temp/stalls.txt`) | `u-review` |

**Run the cheap ones before the expensive ones.** `coc_missing_refs` and `coc_asset_audit` answer
"is this a bug?" without entering Play Mode, and that is the first question in `design-ref.md`'s
rubric. A capture costs a Play Mode cycle; these cost a second.

### Authoring a new verb

Editor assembly, `u-style` throughout, tagged `coc/<area>`. Available after the next recompile — no
registration call.

**Compile it outside `Assets/` first.** Write to `Temp/<scratch>/`, run
`unity command run_script --file <path> --dry_run true`, and only copy into `Assets/Editor/` once it
returns zero diagnostics. A broken `.cs` under `Assets/` drops the Editor into Safe Mode, which kills
the Pipeline server and every command with it.

**`run_script --dry_run` does not validate asmdef references.** It compiles against every loaded
assembly, so a file that passes there can still fail in the project when its `.asmdef` is missing a
reference. Expect one more round of `recompile` → `console --since <cursor>` after copying in. Take
the cursor from `console_status` *before* recompiling so you read only new errors, not the standing
ones.

## Workflow

1. **Check readiness.** `unity pipeline editors --format json`. Confirm `hasPipelinePackage` and
   `pipelineServer.isReachable`. If `safeMode` is true, the project has compile errors and the
   package isn't loaded — fix those first; don't fall back to blind file editing.
2. **Not reachable but package present?** The Editor hasn't resolved the manifest. It resolves on
   window focus. Ask the user to focus it; this cannot be forced from outside.
3. **Discover.** `unity command --format json` for the catalog, filtered by `--tag` or `--query`.
4. **Read before writing.** Answer questions with reads; don't call a mutating command to learn
   something a read already tells you.
5. **Verify.** Every change ends with the loop in [recipes-ref.md](recipes-ref.md): `recompile_status`
   → console → the relevant test filter → a capture if it's visual. A change that isn't verified
   isn't done.
6. **Report** by name, with what was checked and what the check returned.

## Continuous Improvement

When the user gives new CLI-workflow preferences or corrects an approach that should apply
permanently: ask "Should I update this skill file for future sessions?" If yes, Read
`${CLAUDE_SKILL_DIR}/SKILL.md` (and `commands-ref.md` if it's catalog- or pitfall-related), propose
the minimal edit, and apply it.
