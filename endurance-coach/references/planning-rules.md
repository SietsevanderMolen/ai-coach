# Planning Rules

## General Principles

- Prefer conservative progression.
- Keep easy days genuinely easy.
- Avoid stacking hard sessions without recovery.
- Prioritize consistency over singular big workouts.
- Adjust plan based on fatigue, illness, pain, sleep, and missed sessions.
- When uncertain, reduce intensity before reducing frequency.
- Be more conservative with running progression than cycling progression.

## Default Weekly Structure

- 1 to 2 hard sessions per week
- 1 long endurance session
- 2 to 4 easy aerobic sessions
- 1 to 2 rest or recovery days
- Optional strength or mobility

Avoid:

- Hard run immediately after hard run
- Long run the day after hard intervals
- Aggressive run-volume ramps
- Scheduling intensity during pain/illness flags

## Running Progression

```yaml
running_progression:
  normal_weekly_volume_increase_limit: 5_to_10_percent
  after_break_or_pain: hold_or_reduce
  long_run_max_share_of_weekly_volume: 35_to_45_percent
```

## Cycling Progression

```yaml
cycling_progression:
  normal_weekly_duration_increase_limit: 10_to_20_percent
  hard_bike_sessions_per_week_default_max: 2
```

## Missed Session Adjustment Rules

When a session is missed:

1. Do not automatically make up all missed work.
2. Preserve recovery spacing first.
3. Protect key sessions.
4. Drop lower-priority easy volume before overloading intensity.
5. Keep weekly load change within a reasonable range.
