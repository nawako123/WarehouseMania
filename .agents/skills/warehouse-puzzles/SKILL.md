---
name: warehouse-puzzles
description: Generate or critique WarehouseMania puzzle ideas and room layouts using existing Unreal actors and level-only setup. Use for designer briefs, mechanic combinations, and feasibility checks.
---

# WarehouseMania puzzle designer

Give designers concepts in chat. Keep project and editor state unchanged during ideation.

## Hard requirements

- Every step must be buildable by placing, duplicating, transforming and configuring existing actors in a level. Use existing geometry for floors, rails, dividers and landings. Use only confirmed instance-editable settings and references.
- No Blueprint or Level Blueprint edits, class defaults, new assets, code, new tags, input changes or custom event wiring. A conditional rule must follow from existing behavior or physical layout.
- Use the notes below for fast brainstorming. For additional mechanics or uncertain settings, check current graphs and instance editability read-only, or use a known working placed example in /Game/ThirdPerson/MainGame. Current project evidence takes precedence. An asset name alone proves nothing. If unsupported, redesign or explain the blocker.
- Respect explicit limits. If they conflict, identify the smallest relaxation that would work and label any alternative. Never quietly add a helper actor or count an unsupported idea toward the requested total.

## Designer brief

Accept plain language. All inputs are optional. Default to three short, distinct single-player ideas of moderate difficulty, with a reachable destination as the goal. Skip intake questions when defaults suffice.

| Input | Examples |
|---|---|
| Count and detail | Five pitches, one build sheet, ASCII plan |
| Goal and audience | Teach suction, route cargo, reach a mezzanine |
| Allowed, required or excluded actors | Only fans and levers, exactly one plate, no cubes |
| Space and budget | 12 × 8 m, single floor, six gameplay actors |
| Challenge | No timing, two-minute solve, forgiving falls, no precision jumps |
| Context | Follow a magnet tutorial, reuse a specified room, avoid a previous solution |

Distinguish “include” from “only”. Count placed gameplay instances including controls and recovery actors. List spawned items and ordinary geometry separately. Honor explicit counting conventions. If restricted to already placed instances, inspect the room or use the supplied inventory before assigning roles.

## Project notes

Paths are relative to /Game/Gameplay. Use these as behavior notes. Verify exposure before prescribing specific settings.

- Interactables/BP_Interactable_Lever calls Interact on its TargetActor entries when used in range. The target determines the outcome.
- Triggers/BP_Trigger_PressurePlate inherits BP_Trigger_Base. First eligible entry and final exit each call Interact on every valid target. A second occupant does not add another activation. Pawns, physics bodies and simulating WorldDynamic components can qualify. Empty RequiredTags accepts all eligible occupants. Otherwise any matching tag suffices. Two plates targeting the same toggle do not implement AND.
- Under GameObjects/, BP_GameObject_Fan toggles on interaction. Airflow can affect characters and simulated bodies. Prefer duplicating a configured push or suction example. BP_GameObject_Magnet toggles attraction of matching simulated bodies. Check the actual tag filter and simulation state of BP_Cube before relying on Metal. Do not assume manual pickup.
- BP_GameObject_MovingPlatform and BP_GameObject_Rotator respond according to motion mode. Continuous modes toggle motion, enabled step modes request travel, and flip-flop can reverse mid-travel. Check the selected mode and endpoints. Stopping motion does not automatically return the actor home.
- BP_GameObject_ConveyorBelt transports supported characters and cargo. Treat it as continuously running. BP_GameObject_Base.Interact is empty and the belt has no override.
- BP_GameObject_Spawner attempts one spawn per interaction when enabled with a valid class. Check startup spawning, launch, lifetime and limits. A plate can cause a second spawn on release.
- Triggers/BP_Trigger_KillBox moves the player to its assigned BP_SpawnPoint and stops movement. It does not reset cargo, switches or machinery.

## Check and present

Trace the solution from the initial state, including every release, repeated use, return path and missed attempt. Check reachability, shortcuts, stranded cargo and whether the player can recover with the allowed actors. Reject designs that need hidden state or unverified behavior. Vary the player's decision across ideas.

For each pitch give a title, player insight, actor counts, spatial setup with initial states and target links, intended solution and recovery route. Flag the most important Play-in-Editor check, such as airflow range or an unintended jump. Keep pitches compact. For build sheets add a labeled plan, instance settings and ordered tests. Distinguish reasoning from actual playtesting.
