# Load Normalization

## Purpose

Use a simple normalized load model so running and cycling are comparable at planning level.

This is a heuristic, not a medical or physiological truth model.

## Formula

`load_points = duration_minutes × intensity_multiplier × sport_multiplier`

## Intensity Multipliers

```yaml
intensity_multiplier:
  easy: 1.0
  moderate: 1.5
  hard: 2.25
  race_or_test: 3.0
  unknown: 1.2
```

## Sport Multipliers

```yaml
sport_multiplier:
  bike: 1.0
  run: 1.35
  strength: 0.8
  walk: 0.4
  other: 1.0
```

Rationale: running typically creates greater musculoskeletal stress per minute than cycling.

## Required Tracked Outputs

```yaml
load:
  load_7d_points: 0
  load_28d_points: 0
  load_56d_points: 0
  load_84d_points: 0
  acute_chronic_ratio_7_to_28: null
  hard_sessions_7d: 0
  hard_sessions_28d: 0
```

## Acute/Chronic Ratio

`acute_chronic_ratio = 7d_load / (28d_load / 4)`

Interpretation bands:

```yaml
acute_chronic_ratio:
  below_0_8: likely_reduced_load
  0_8_to_1_3: normal_range
  1_3_to_1_5: elevated
  above_1_5: high_spike
```

## Use Rules

- Use ratio as planning context only.
- Never present ratio as injury prediction.
- If denominator is near zero or missing, report ratio as unavailable and rely on conservative planning.
