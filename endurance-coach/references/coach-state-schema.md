# Coach State Schema

Use this persistent object as the canonical coach state.

```yaml
coach_state:
  athlete_profile:
    name: null
    primary_sports:
      - running
      - cycling
    experience_level: null
    age: null
    sex: null
    height_cm: null
    weight_kg: null

  goals:
    primary_goal:
      type: null # e.g. 5k, 10k, half_marathon, ftp, fondo, general_fitness
      target_date: null
      target_performance: null
    secondary_goals: []

  training_phase:
    current_phase: base # base, build, peak, taper, recovery, maintenance
    phase_started: null
    next_phase: null

  availability:
    preferred_training_days: []
    unavailable_days: []
    max_sessions_per_week: null
    max_run_days_per_week: null
    max_bike_days_per_week: null
    preferred_rest_day: null

  constraints:
    injury_history: []
    current_pain_or_injury_flags: []
    illness_flags: []
    equipment_constraints: []
    schedule_constraints: []

  current_fitness:
    recent_load_7d_points: null
    recent_load_28d_points: null
    recent_load_56d_points: null
    recent_load_84d_points: null
    weekly_run_volume_km: null
    weekly_bike_volume_minutes: null
    longest_run_28d_km: null
    longest_ride_28d_minutes: null
    estimated_ftp: null
    estimated_threshold_pace: null
    estimated_max_hr: null

  recovery:
    fatigue_level: unknown # low, moderate, high, unknown
    sleep_quality: unknown
    soreness_notes: []
    last_full_rest_day: null

  trends:
    run_volume_direction: unknown # decreasing, stable, increasing
    bike_volume_direction: unknown
    intensity_direction: unknown
    consistency: unknown

  planning:
    current_week_plan: []
    next_key_session: null
    sessions_to_avoid: []
    last_plan_update: null

  last_updated: null
```

## Update Rules

- Do not overwrite fields without evidence from summaries or explicit user input.
- Keep null/unknown fields when information is unavailable.
- Update `last_updated` on any meaningful state change.
- Record temporary constraints (illness, travel, pain flags) promptly.
- Align `planning.current_week_plan` and `planning.next_key_session` with current recommendation.
