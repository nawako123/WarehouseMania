---
name: warehouse-blockout
description: Build, revise and playtest a WarehouseMania puzzle blockout in Unreal Editor from a selected pitch, pasted concept or custom designer brief. Use for actual level placement and wiring. For ideas alone use warehouse-puzzles.
---

# WarehouseMania puzzle blockout

When asked to build, use the live Unreal Editor to create a playable graybox, test it and report the result. A written layout alone is incomplete. For a preview or feasibility request, stay read-only.

Read the **Project notes** and level design restrictions in [warehouse-puzzles](../warehouse-puzzles/SKILL.md) for mechanics. Its chat-only workflow applies to ideation. Use the Unreal MCP skill for editor operations. Discover current schemas and applicable project skills. Inspect current graphs and working instances when behavior or editability matters.

## Resolve the brief

Accept a title or number from the conversation, a pasted pitch or a completely custom idea. Carry forward the chosen idea's constraints. If a reference is missing or ambiguous, ask for the pitch or selection. Do not silently substitute a different puzzle.

All additional inputs are optional. Accept natural language and infer reasonable omissions.

| Designer input | Default |
|---|---|
| Map, anchor actor or XYZ in cm, facing, footprint, height, grid | Verified empty loaded space in the active WarehouseMania gameplay level, aligned to nearby architecture |
| Entry, exit, objective, connections to existing rooms | Self-contained room with a safe entry and distinct reachable exit landing |
| Allowed, required or excluded actors, instance budget | Existing project mechanics appropriate to the brief, minimal supporting geometry |
| Difficulty, solve time, timing tolerance, jumps, recovery | Forgiving margins, visible cause and effect, retry without restarting |
| Area name, folder, label conventions, assembly roots, new build or revision | Match the target area and nearby authored assemblies. Use a descriptive area folder for a new room. |
| Validation depth, retry count, save preference | Static checks plus normal-input PIE, up to three repair passes, persist only scoped changes |

Examples of requests

- “Build idea 2 beside the selected platform, facing +Y, within 12 × 9 m. No jump shortcuts.”
- “Build a room where I have to turn off a crosswind before taking a vertical fan to the exit. One lever, two fans. Leave it unsaved.”
- “Revise the loading bay blockout to remove precision jumps. Keep its entrance and wiring.”

## Feasibility before mutation

1. Confirm the editor project, active map, loaded region, target level, data layers, world partition state, selection if relevant, dirty packages and PIE state. MainGame is under /Game/ThirdPerson. Never infer the editing target from GameDefaultMap. Avoid switching maps with unsaved edits or interrupting an existing play session. If the destination cannot be resolved safely, ask for a map or anchor.
2. Use existing placed or placeable project actors and existing meshes only. Allow transforms, exposed instance properties and existing actor-reference arrays. No new gameplay classes, Blueprint or Level Blueprint edits, default changes, custom logic, input changes or new content assets. Respect “already placed only” literally. If a required mechanic cannot work, explain the exact conflict and request the smallest necessary design change before building.
3. Define entry and success conditions. Inventory gameplay instances, recovery actors, spawned items and geometry separately. Map each control to its targets and initial states. Walk through each action, including releases, repeated toggles, missed rides, lost cargo and retries. Ensure reachability from the previous step. Fix dead ends in the plan. For small discrete puzzles enumerate reachable control states and check a path to success or recovery from each. Treat continuous physics separately.
4. Measure the actual player capsule, movement capabilities, interaction reach, mesh bounds, pivots, collision, active volumes and moving endpoints. Lay out in centimetres (1 m = 100 cm). Reserve the full moving, airflow and launch envelopes, headroom and camera space. Check surrounding geometry and unloaded cells before treating space as free. Preserve nearby routes and avoid accidental overlaps with existing puzzles.

## Build in the editor

- Establish a recovery point and record preexisting dirty state before bulk edits. Preserve unrelated work. Prefer a scoped editor transaction and keep an exact list of created actor paths and original values for edits. Never save unrelated dirty packages or perform global cleanup.
- Place the floor, boundaries, sightlines, safe return route and exit first. Use existing simple collision geometry such as /Game/LevelPrototyping/Meshes/SM_Cube after checking its dimensions. Keep controls readable from the approach and show their effects where possible. Avoid decorative passes.
- Place mechanisms, controls and recovery actors. Apply the Outliner and assembly rules below before wiring. Configure initial states and local endpoints, then wire references using actual instances. Check duplicated actors for stale target arrays, spawn points, attachments and cross-room links. Avoid adding a competing PlayerStart. Use a scoped play start for an isolated room.
- Read back transforms, bounds, exposed settings and references after construction scripts run. Inspect the built room from above and from player height. Check every tool result. On failure inspect what actually changed before retrying. Never duplicate a partial build. Revise only positively identified actors in scope.

## Outliner and assembly rules

Inspect the target area's folders, actor labels and actual attachment trees before placing anything. Compare analogous assemblies in MainGame. Prefer deliberate role and action names over older defaults or auto-numbered duplicates. Apply these rules to every new actor, including copies, geometry and repair additions. Leave existing labels, folders and attachments intact unless their revision is requested.

### Labels and folders

- Set the editor actor label only. Preserve asset names, generated object identifiers, tags and Blueprint names. Use actor paths or handles for edits and wiring.
- Follow the lever pattern LEVER_<Verb><Target> seen in LEVER_MoveMagnet and LEVER_ToggleMagnet. For other actors use PascalCase role names with a meaningful qualifier when needed, following CrateSpawner, CrateTargetTrigger and RaisingBridge_Far. Where no clear precedent exists, describe purpose and location. Examples for new labels include CrateSpawner_Infeed, SpawnBoxWall_InfeedLeft, SpawnBoxHood_Infeed, PressurePlate_ReturnBridge and KillBox_CranePit. Use assembly-local left and right consistently relative to the output direction.
- Make labels unique within the room. Distinguish near/far, input/output or function before numbering genuinely repeated pieces in spatial order. Replace inherited BP_ or SM_ defaults, generic Actor, Floor7, Hood959 and arbitrary copy suffixes on new actors.
- Reuse the appropriate area root such as IntroArea or Area2Magnet. For a separate new area, follow the local area naming pattern after checking available names. Use relevant subfolders such as SpawnBox, CrateTarget, Lever, Railings or Magnet Crane. Create only meaningful groups. Keep each assembly together under its root's folder, including children where supported. Avoid parallel folder trees for the same area.

### Pieces that move together

- Use real transform attachments for rigid assemblies. A folder alone cannot move them together. Prefer the existing functional actor as the single parent with a useful pivot and unit scale. Use a neutral existing scene root only when needed and allowed. Do not introduce a new Blueprint or extra gameplay behavior.
- All three MainGame crate stations use the spawner itself as parent. Attach that station's fixed walls, supports, hood and any integral chute to its own spawner root so a designer can move or rotate it in one operation. Leave spawned cargo, remote controls, independent belts, shared floors and other stations outside the tree.
- Follow the same principle for a lever and its console, a moving bridge and its rails, or a crane carriage and its mounted magnet. Check which component actually moves. Keep stationary supports independent. A target reference alone never implies parenting.
- Check mobility, physics, absolute transform flags, scale inheritance and level or partition compatibility. Keep world transforms on attachment, verify local offsets and prevent cycles, double motion or links back to a copied source. Preserve functional component hierarchies. If a safe attachment is impossible, flag the exception instead of silently changing physics or mobility.

### Acceptance checks

Read back labels, folder paths, direct parents and descendants against the build inventory. Fix missing, duplicated or misplaced parts. For each new movable assembly, capture transforms, translate and yaw just the root temporarily in the editor, verify every intended child follows with unchanged local offsets and independent actors stay put, then restore the exact pose even on failure. Recheck world transforms, collision, references, spawn arrow and clearance before saving. For spawners verify in PIE that cargo exits freely and moves independently. Report any unverified checks.

## Prove the route

1. **Static checks.** Sweep the player's upright capsule along walking segments using the matching collision profile. Trace floor support, slopes, headroom, landing space and guardrails. Check interaction reach and endpoint clearance, including the return route. Look for bypasses around walls, across gaps and via unintended trigger overlaps. Sweeps alone cannot establish jump or physics feasibility.
2. **Runtime checks.** Start a fresh local Play-in-Editor session at the intended entry using the normal game mode and pawn. Confirm the pawn and starting state. Use normal movement and interaction through the available input tools, observing PIE actors after each step. Verify target changes, player location and the actual goal condition. Do not teleport through steps, invoke gameplay functions directly, force states, or use editor-world actors as runtime evidence.
3. **Failure and recovery.** Attempt a plausible shortcut and a likely mistake, then recover and complete the puzzle. Check what persists after respawn. For physics or timing puzzles repeat the intended route from a fresh start and record successes versus attempts. Stop only sessions you started. Apply fixes in the editor world and rerun affected checks and the complete route.
4. **Stop honestly.** Respect explicit test limits. If runtime control, observation or a required tool is unavailable, complete independent checks and give exact manual steps for remaining tests. If still blocked after the repair budget, identify the failing step and leave a clearly described draft. Never describe a static review or simulated state trace as a successful playthrough.

## Handoff

After PIE, verify editor-world changes and save only the intended build when safe and requested or defaulted. Check persistence including external actor packages. If scoped saving is impossible without including other work, leave the changes unsaved and explain. Frame the room in the editor if appropriate.

Report map, Outliner folder paths, assembly root labels, attachment test results, entry coordinates and facing, actor counts, target links, assumptions, shortest known solution, retry path and save status. Give actual test observations and outstanding risks. Use **PIE solved** only for an observed normal-input completion, **Static checks only** for an unplayed layout, or **Blocked** for failed construction or playthrough. State recovery and bypass results separately. A successful route does not establish that every player action is recoverable.
