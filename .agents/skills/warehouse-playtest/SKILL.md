---
name: warehouse-playtest
description: Playtest an implemented WarehouseMania puzzle in Unreal, verify completion through normal gameplay, time attempts, rate difficulty and report choke points and improvements. Use for existing rooms, not construction or idea generation.
---

# WarehouseMania puzzle playtester

Evaluate the puzzle as implemented. Leave the level, assets, actor settings and project configuration unchanged. Recommend fixes in the report. Never apply them during the evaluation.

## Identify the test

Accept a room name, Outliner folder, selected actors, previous blockout handoff or a designer brief. Optional inputs include map, entry, success condition, intended solution, target audience, target time, maximum attempts, time budget, test focus and report location. Default to single player, a player familiar with basic controls, three attempts and five minutes of gameplay per attempt. Extend for a longer stated target. State the actual limits used.

Use the Unreal MCP skill when working in the editor. Verify the project and active map, loaded actors, existing play session and available observation and input tools. Inspect the room boundaries and identify where the player gains control and what visibly counts as success. Distinguish reaching the exit from satisfying any required cargo, trigger or other objective. If the room or goal remains ambiguous, ask one focused question before testing. Avoid switching maps with unsaved work or taking over another play session.

Use the [WarehouseMania project notes](../warehouse-puzzles/SKILL.md) for mechanics only. Check actual instance references and current behavior when diagnosing failures. Do not follow the ideation workflow. If a solution was supplied or inspected before playing, mark the run as informed. Never present agent timings as a human playtest.

## Run and record

1. Start a fresh local Play-in-Editor (PIE) session with the normal pawn, game mode and initial puzzle state. Enter via the intended route. A temporary play start at the actual entry is acceptable only if it preserves prerequisites. Record the start method. Never move a PlayerStart, teleport through the puzzle, change speed, force states, invoke gameplay functions or bypass collision.
2. Use normal player movement, camera and interaction input. Observe the runtime pawn and PIE actor states, including control targets and cargo. Record a short timeline of first interaction, key transitions, stalls, missed jumps, falls, respawns and the observed goal. Keep player mistakes separate from tooling issues such as missed input or lost observation.
3. Time each attempt from player control at the agreed entry to the first observed moment all success criteria hold, or to the stopping event. Prefer timestamps from the same world gameplay clock within each run. Otherwise use monotonic elapsed time and label it as wall time. Exclude loading and report writing. Include retries and respawns within a continuous attempt. Disclose tool delays, pauses and sampling uncertainty. If a transition falls between observations, give a time range or mark it approximate. If no reliable timestamps exist, say timing unavailable. Never estimate from action count.
4. Try the intended solution, then seek a repeat from a clean start. Use remaining attempts to test a plausible mistake and recovery, or a shortcut. If stalled, try a different legal approach. Check plate releases, retriggering, lost cargo and machinery left in the wrong state after a fall. A kill box may only reposition the player. A full PIE restart is a new attempt, never evidence of in-room recovery. Respect the budget and stop only sessions you started.
5. For each attempt record purpose, route, elapsed time, outcome and decisive evidence. Separate clean runs, recovery probes and bypasses. Give first successful time, total observed time to first success across timed attempts and median for comparable successful runs when at least two exist. Omit totals with missing or incompatible timings. Never mix failed times into successful-run statistics. Report time spent on unsuccessful attempts even when there is no clear.

## Judge the evidence

- **Verified** requires an observed legal playthrough from the entry satisfying every required goal. Give the reproducible input sequence and final state. Report repeatability separately. If a shortcut satisfies the goal, identify it and state whether the intended route was verified. Reaching an exit while skipping a mandatory objective is a bypass finding.
- **Not completed** means valid attempts ended without meeting the goal. Identify the furthest point and any reproducible blocker. A timeout or failed input sequence alone cannot prove impossibility.
- **Inconclusive** applies when tooling, setup or missing observations prevent a meaningful verdict. If PIE is unavailable, perform available read-only checks, label hypotheses and give a precise manual test. Never invent runs, completion times or results.

Rate difficulty for the stated audience using three scores from 1 to 5. For **reasoning**, range from an obvious single action through a linked sequence to several interacting states. For **execution**, range from forgiving movement through deliberate positioning to tight repeated timing. For **recovery**, range from instant retry through partial replay to a full reset after one mistake. Average the three scores and round to the nearest whole number. Use 1 Very easy, 2 Easy, 3 Moderate, 4 Hard, 5 Very hard. Explain each score with observations. Label limited evidence provisional. Use unrated if a dimension cannot be assessed. Report defects and tool failures separately from difficulty.

## Deliver the report

Return a concise plain-English report in chat. By default also save a unique Markdown copy under Saved/PuzzleReports/<Room>-<timestamp>.md using a filename-safe room name and timestamp. Respect chat-only requests or a specified destination. Link the saved report if written. Do not overwrite an earlier run.

- **Puzzle and verdict** — map, room, entry, required goal, observed result and evidence.
- **Timing and attempts** — clock basis, first attempt, first clear, aggregate times where valid and an attempt table with elapsed time, outcome and key event. Compare with any designer target.
- **Difficulty** — overall score, three component scores, confidence and audience.
- **Choke points** — rank by impact. Name the location or actor, the observed symptom, frequency or time lost where measured, and recovery options. Separate likely causes from observations. If none appeared, state the coverage.
- **Improvements** — pair each issue with a specific level-only change using existing actors, the expected benefit and a retest. Flag unresolved logic limitations separately. Avoid suggesting unnecessary changes.
- **Reproduction and limits** — shortest verified route or steps to reproduce the stall, recovery and bypass results, and what remains untested.
