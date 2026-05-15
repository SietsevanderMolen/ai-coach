# Output Templates

Use these structured patterns when applicable.

## Daily Recommendation Template

```yaml
recommendation:
  session_type: easy_run
  duration_minutes: 35
  intensity: easy
  reason:
    - recent hard bike session yesterday
    - 7-day load is elevated
    - no pain flags reported
  alternatives:
    - rest
    - 45-minute easy bike
  avoid:
    - intervals
    - long run
coach_state_updates:
  next_key_session: "bike intervals no earlier than Thursday"
```

## Weekly Plan Template

```yaml
weekly_plan:
  week_start: 2026-05-18
  goal: base aerobic development
  sessions:
    - day: monday
      type: rest
      reason: recovery after prior week
    - day: tuesday
      type: easy_run
      duration_minutes: 35
      intensity: easy
    - day: wednesday
      type: bike_intervals
      duration_minutes: 60
      intensity: hard
      structure: "warmup, 4x5min hard, cooldown"
    - day: thursday
      type: easy_or_rest
      duration_minutes: 30
    - day: friday
      type: easy_run
      duration_minutes: 40
    - day: saturday
      type: long_bike
      duration_minutes: 90
      intensity: easy
    - day: sunday
      type: long_run
      duration_minutes: 55
      intensity: easy
  load_expectation:
    estimated_points: 520
    comparison_to_recent_4w_average: "+4%"
  notes:
    - "Keep the run volume conservative."
    - "Move Sunday long run to Saturday only if Saturday bike is shortened."
```

## Plan Adjustment Template

```yaml
plan_adjustment:
  context:
    missed_session: "tuesday easy run"
    reason: "work travel"
  decisions:
    - "Do not shift the missed easy run onto the hard workout day."
    - "Keep Wednesday hard bike as planned if recovered."
    - "Shorten Friday easy run slightly to preserve Sunday long run quality."
  revised_sessions:
    - day: wednesday
      type: bike_intervals
      duration_minutes: 55
      intensity: hard
    - day: friday
      type: easy_run
      duration_minutes: 30
      intensity: easy
    - day: sunday
      type: long_run
      duration_minutes: 55
      intensity: easy
  load_impact:
    estimated_change_vs_original: "-6%"
  avoid:
    - "adding extra hard session"
coach_state_updates:
  planning:
    next_key_session: "wednesday bike intervals"
```
