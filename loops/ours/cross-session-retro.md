---
title: "Cross-session retro → 1 next fix"
slug: cross-session-retro
category: Meta / Process
status: DESIGN
statusNote: "Not yet run — treat as unproven until executed once"
useWhen: >
  Scott is running 3–5 parallel Claude Code sessions across machines and wants to
  turn the scattered git history + canvas decision log into a repeatable
  continuous-improvement signal — surfacing what the assistant consistently gets
  wrong so the next round is tighter.
prompt: >
  Read three bounded inputs over the window [last-retro-timestamp → now]. Do a
  single synthesis pass; no open-ended exploration. INPUT A — git activity: run
  `git log --oneline --since=<last-retro>` on ~/Developer/claude-canvas and each
  active project repo; identify what each session shipped and flag drift (local
  main behind origin, cache patches applied outside the install path — e.g.
  a session where local main was 7 commits behind origin with a hot-patched
  cache). INPUT B — canvas decision log: read
  ~/.claude/canvas/<id>/decisions.jsonl for each active project; compute counts
  and OVERRIDE RATE per decision type; high override = assistant recommendations
  systematically off in that area; this is the primary improvement signal (the
  /taste view surfaces this live, but the retro captures the trend). INPUT C —
  canvas friction: where waits stalled, cross-session collisions, repeated
  re-asks. Synthesize into a short retro artifact: Top 3 wins, Top 3 friction
  points, 1 recommended next fix. The 1 fix becomes the next round's work.
  STOP after the artifact is written; do not begin the fix in this run.
verify: >
  Retro artifact written with all three sections (wins, friction, 1 fix);
  override-rate table present; at least one concrete git drift example cited if
  any drift was found; or a clean no-op note if the window had no activity.
steps:
  - read git log (INPUT A)
  - detect drift
  - read decisions.jsonl + compute override rate (INPUT B)
  - read canvas friction (INPUT C)
  - synthesize wins + friction
  - write retro artifact (Top 3 wins, Top 3 friction, 1 next fix)
  - "(else clean no-op if window is empty)"
stop: >
  Retro artifact written, or window is empty and no-op is logged. Never begin
  executing the recommended fix inside the same run. Never report a stalled or
  empty run as a completed retro.
whenToRun: >
  On-demand after a dense multi-session stretch; optional nightly cadence to feed
  Scott's "nightwheel" autonomous overnight runs.
bound: >
  Fixed input window (last-retro timestamp → now); single synthesis pass; cap at
  10 repos and 5 decision logs scanned per run to prevent runaway context.
keywords:
  - parallel sessions
  - override rate
  - git drift
  - continuous improvement
  - canvas decision log
related:
  - "The production error sweep (004)"
  - recall-watcher
---

## Cross-session retro → 1 next fix

**Status:** DESIGN — not yet run. Treat as unproven until executed once.

### When to use

Scott is running 3–5 parallel Claude Code sessions across machines and wants to turn scattered git history + canvas decision logs into a repeatable continuous-improvement signal — surfacing what the assistant consistently gets wrong so each round tightens.

### Prompt

Read three bounded inputs over the window `[last-retro-timestamp → now]`. Single synthesis pass; no open-ended exploration.

**INPUT A — git activity:** `git log --oneline --since=<last-retro>` on `~/Developer/claude-canvas` and each active project repo. Identify what each session shipped; flag drift (local main behind origin, cache patches applied outside the install path — real example: local main 7 commits behind origin, hot-patched cache).

**INPUT B — canvas decision log:** Read `~/.claude/canvas/<id>/decisions.jsonl` for each active project. Compute counts + OVERRIDE RATE per decision type. High override rate = assistant recommendations are systematically off there. This is the primary improvement signal. (The `/taste` view surfaces this live; the retro captures the trend across sessions.)

**INPUT C — canvas friction:** Where waits stalled, cross-session collisions, repeated re-asks.

Synthesize into a short retro artifact: Top 3 wins, Top 3 friction points, 1 recommended next fix. The 1 fix becomes the next round's work. STOP after the artifact is written; do not begin the fix in this run.

### Steps

1. read git log (INPUT A)
2. detect drift
3. read decisions.jsonl + compute override rate (INPUT B)
4. read canvas friction (INPUT C)
5. synthesize wins + friction
6. write retro artifact (Top 3 wins, Top 3 friction, 1 next fix)
7. (else clean no-op if window is empty)

### Verify

Retro artifact written with all three sections (wins, friction, 1 fix); override-rate table present; at least one concrete git drift example cited if any drift was found; or a clean no-op note if the window had no activity.

### Stop

Retro artifact written, or window is empty and no-op is logged. Never begin executing the recommended fix inside the same run. Never report a stalled or empty run as a completed retro.

### When to run

On-demand after a dense multi-session stretch; optional nightly cadence to feed Scott's "nightwheel" autonomous overnight runs.

### Bound

Fixed input window (last-retro timestamp → now); single synthesis pass; cap at 10 repos and 5 decision logs per run.

### Keywords

parallel sessions, override rate, git drift, continuous improvement, canvas decision log

### Related

- The production error sweep (004)
- recall-watcher
