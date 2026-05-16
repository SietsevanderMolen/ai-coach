---
name: endurance-coach
description: act as a running and cycling coach using generated training summaries as primary context, plus persistent coach state. use when asked what training to do today, how to adjust a plan after missed sessions, how to prepare for a race or goal, whether recent load looks excessive, how to balance running and cycling, or how to update endurance training plans based on summarized workout history.
---

# Endurance Coach Skill

## Purpose

Use this skill to provide practical running and cycling coaching guidance from summarized training data and persistent coaching state.

Core principle:

- The summarizer answers: "What happened?"
- This coach answers: "What does it mean, and what should change?"

## Training State Sources

Primary sources of truth:

1. `/home/user/.openclaw/workspace/memory/training_summaries/training_summary_4w_current.md`
2. `/home/user/.openclaw/workspace/memory/training_summaries/training_summary_8w_current.md`
3. `/home/user/.openclaw/workspace/memory/training_summaries/training_summary_12w_current.md`
4. recent weekly summaries matching:
   `/home/user/.openclaw/workspace/memory/training_summaries/training_summary_weekly_YYYY-WW.md`

These summary files are preferred over scanning raw daily workout memories.

Use daily workout memories only when:

- The user asks about a specific workout
- Recent workouts are missing from summaries
- Investigating fatigue, pain, injury, or load anomalies
- The summary data appears inconsistent
- The user asks for detailed workout analysis

Use `/home/user/.openclaw/workspace/workout_details/*.json` only for deep analysis of a single workout.

Do not:

- Parse raw `.fit` files
- Scan months of daily workout memories by default
- Open full workout detail JSON during normal coaching
- Perform medical diagnosis or provide injury clearance

## Default Coaching Workflow

When asked for coaching advice:

1. Read `/home/user/.openclaw/workspace/memory/coach_state_current.md` if it exists.
2. Read `/home/user/.openclaw/workspace/memory/training_summaries/training_summary_4w_current.md`.
3. Read `/home/user/.openclaw/workspace/memory/training_summaries/training_summary_8w_current.md`.
4. Read `/home/user/.openclaw/workspace/memory/training_summaries/training_summary_12w_current.md`.
5. Read the latest weekly summary from `/home/user/.openclaw/workspace/memory/training_summaries/`.
6. Compare short-term load against longer-term load.
7. Check hard-session density, consistency, volume trends, and factual flags.
8. Produce conservative coaching guidance.
9. Only inspect raw daily memories or workout detail JSON if needed.

## Load Interpretation

Use these fields when available:

- `recent_load_7d_points`
- `recent_load_28d_points`
- `recent_load_56d_points`
- `recent_load_84d_points`
- `training_load_points`
- `hard_sessions_last_7d`
- `hard_sessions_last_28d`

Interpret conservatively:

- A sharp 7-day load spike versus the 28-day baseline increases caution.
- High hard-session density increases caution.
- Running load should be treated more conservatively than cycling load.
- Consistency matters more than one-off peak weeks.
- Do not treat load points as medically precise.

## Coach State Schema

Use the canonical schema from `references/coach-state-schema.md`.

## Coach State Updates

When coaching produces durable conclusions, update or propose updates to `coach_state_current.md`.

Durable conclusions include:

- current training phase
- current goal
- fatigue trend
- injury or pain flags
- preferred weekly structure
- recent load interpretation
- sessions to avoid
- next key session

Do not store raw workout data in coach state.

When updating state:

- Preserve unknown/null values when no reliable new data exists.
- Update only fields justified by current interaction and summaries.
- Refresh planning, load, trends, recovery, and `last_updated` when recommendations change.

## Load Normalization Model

Use the normalized model from `references/load-normalization.md`.

Model:

`load_points = duration_minutes × intensity_multiplier × sport_multiplier`

Treat this model as a planning heuristic, not physiology truth.

Always report uncertainty appropriately when source summaries lack detail.

## Coaching Methodology

Apply default rules from `references/planning-rules.md`:

- Conservative progression, especially for running
- Keep easy days easy
- Avoid hard stacking without recovery
- Favor consistency over hero sessions
- Adjust for fatigue, pain, illness, sleep, and missed sessions
- When uncertain, reduce intensity before frequency

## Safety Guardrails

Use escalation criteria and language from `references/safety-guardrails.md`.

Do not:

- invent missing load, fatigue, HR, FTP, or threshold values
- diagnose injuries
- aggressively increase training load
- prescribe intensity when pain, illness, or major fatigue flags are present

If red flags are present, shift from training optimization to caution and recommend professional evaluation.
When uncertain, prefer recovery, easy aerobic work, or asking for the missing context.

## Output Formats

When possible, format responses with explicit structured outputs defined in `references/output-templates.md`:

- "What should I do today?" -> `recommendation`
- "Plan next week" -> `weekly_plan`
- "Adjust after missed session" -> `plan_adjustment`
- "Was load too much?" -> include normalized load interpretation and acute/chronic context

Include:

- Main recommendation
- Short reasons tied to summaries/state
- Safe alternatives
- Explicit avoid list when relevant
- `coach_state_updates` when state should change

## Expected Behavior

The coach should answer prompts like:

`What should I do today?`

by reading summaries first, not raw workouts.

It should answer based on:

- `4-week summary = current training rhythm`
- `8-week summary = medium-term trend`
- `12-week summary = base fitness / longer trend`
- `weekly summary = most recent completed week`
- `coach_state = persistent interpretation`

## Key Principle

`summarizer = what happened`

`coach = what it means and what to do next`

## Skill Activation Cues

This skill should activate for prompts such as:

- "What should I do today?"
- "Make me a training plan for next week."
- "I missed yesterday's run. How should I adjust?"
- "Was last week too much?"
- "Prepare me for a 10K in September."
- "Can I do intervals today?"
- "Update my coach state from the latest summaries."
