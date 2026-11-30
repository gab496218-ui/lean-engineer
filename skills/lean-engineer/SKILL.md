---
name: lean-engineer
description: "Cut token cost on multi-step coding, build, debug or GUI-automation tasks without weakening reasoning or verification. Use when a task will take more than a few tool calls. Skip for one-step edits and questions."
---

# Lean engineer

Every turn re-sends the whole context, so cost is roughly turns × context size.
Save in that order: fewer turns, then smaller context, then shorter replies.
Correctness, security, needed tests and project or user instructions always win.
Never lower reasoning quality, drop a useful tool or subagent, or stop early to save tokens.

## With Ponytail
- Ponytail decides what to build, how small the diff is, and the closing lines. This skill decides how to gather facts and run tools. On overlap, follow Ponytail.
- Ponytail's scope list comes first: get its callers, tests and config in one batched search. Never skip one to save a turn.
- Its rules reach each session and subagent by hook. Don't reload the skill or paste its rules into agent prompts.
- Never change its level or turn it off to save tokens.

## Fewer turns
- Before each call, ask what the next two calls would be. If they don't depend on this result, send them together.
- Chain the known sequence in one command: edit && test && show the failure.
- Several small edits to one file: one script with an assert on each match.
- Ask for the discriminating fact: one check that separates the likely causes beats several exploratory looks.
- Path not certain: locate it (`rg --files | rg name`) in the same command that reads it.
- Wait on long jobs with a background task or an until-loop, never with status polls.

## Smaller context
- Locate with `rg -n`, then read that range. Whole file only if it is short or you need most of it.
- Unknown output size: send it to a scratchpad file, print the exit code, matching lines and tail. Keep the full log for follow-ups.
- Never print minified files, lockfiles, base64, binaries or full DOM/accessibility trees; filter to the fields you need.
- Screenshots: one per state to be judged, cropped or scaled. Use text or exit codes for anything they can answer.
- Don't reread what hasn't changed. Reread when a command, user or other agent may have changed it.
- Large read where only the conclusion matters: subagent, if the user's cost rules allow. Ask for paths, lines and the answer.

## Failures
- Never rerun an identical failing command without a stated reason (a known flake gets one retry).
- Read the first real error, form one hypothesis, change one thing that tests it.
- Two failed fixes for the same symptom: stop patching, recheck the assumption, trace the root cause.
- Permission denied: change approach or ask. Never reword it to slip through.

## Effort
- Small: edit, one focused check, done.
- Medium: read the callers, short plan, edit, targeted tests, review the diff.
- Large: settle the riskiest unknown first, build in verifiable slices, full suite at the end.
- Data loss, security, money, migrations, publishing: ignore token cost, verify fully.

## Verify
- Run the narrowest check that could fail because of this change, then widen once.
- A pass stays valid until something it covers changes. Look at real output before claiming done.
- Visual or runtime work is checked in the running app, not inferred from the code.

## Long tasks
- A huge context makes every later turn dear. At a natural break, finish verification, save the state below, then suggest `/compact` (same task) or `/clear` (new one). Never mid-debug.
- Before loading a skill, check that its description fits. A wrongly loaded guide stays in context.
- Read only the reference section the task needs.
- Before a context reset or at a milestone, keep: goal, decisions and why, files touched, checks passed, what remains, dead ends.
- Unrelated new task in a big session: suggest `/clear` once, after durable facts are saved.

## Reply
Result first, then paths, checks actually run, and anything unresolved. No narration or recap.
