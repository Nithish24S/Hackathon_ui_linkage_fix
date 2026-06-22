MISMATCHES FOUND — REVIEW BEFORE PRESENTING

## Task 1 — Run the validated forecast and dump raw output

### 1. Parser fix used by the live forecast path
- The `load_workbook(..., data_only=True)` fix is in `WorkbookParser.parse()` inside [final/demo_ready/step_6/backend/app/parsers/workbook_parser.py](final/demo_ready/step_6/backend/app/parsers/workbook_parser.py).
- This is in the active forecast path because:
  - [final/demo_ready/step_6/backend/app/api/routes/upload.py](final/demo_ready/step_6/backend/app/api/routes/upload.py) calls `WorkbookParser(temp_path).parse()` when a workbook is uploaded.
  - [final/demo_ready/step_6/backend/app/api/routes/forecast.py](final/demo_ready/step_6/backend/app/api/routes/forecast.py) reads the stored session state and then calls the forecast pipeline.
  - [final/demo_ready/step_6/backend/app/main.py](final/demo_ready/step_6/backend/app/main.py) registers the `/api/forecast` route used by the dashboard.

### 2. Verified forecast output from the validated workbook
The forecast fields come from `ForecastResult` in [final/demo_ready/step_6/backend/app/api/models_phase3.py](final/demo_ready/step_6/backend/app/api/models_phase3.py), and the deterministic calculation logic is in `ForecastEngine.calculate()` inside [final/demo_ready/step_6/backend/app/engines/forecast_engine.py](final/demo_ready/step_6/backend/app/engines/forecast_engine.py).

```json
{
  "target_end_date": "2025-05-11T00:00:00",
  "expected_finish_date": "2025-10-15T09:43:47.027027",
  "expected_delay_days": 157.41,
  "remaining_effort_hours": 1410.0,
  "completion_percentage": 0.49368863955119213,
  "projected_velocity": 92.5,
  "on_track": false,
  "raw_remaining_effort_hours": 722.0,
  "critical_path_remaining_hours": 168.0,
  "spillover_penalty_hours": 688.0,
  "blocker_penalty_hours": 4230.0,
  "forecast_adjusted_effort_hours": 1410.0,
  "delay_breakdown": {
    "planned_window_days": 111.0,
    "days_elapsed": 55.0,
    "remaining_days_total": 213.41,
    "remaining_days_base_work": 109.28,
    "remaining_days_spillover": 104.13,
    "remaining_days_blocker_loss": 0.0,
    "expected_delay_days": 157.41
  },
  "schedule_diagnostics": {
    "is_additive": false,
    "base_schedule_days": 27.32,
    "spillover_days": 26.03,
    "blocker_days": 160.05,
    "critical_path_days": 0.0,
    "diagnostic_total_days": 213.41
  },
  "effort_breakdown": {
    "raw_remaining_effort_hours": 722.0,
    "critical_path_remaining_hours": 168.0,
    "spillover_penalty_hours": 688.0,
    "blocker_penalty_hours": 4230.0,
    "forecast_adjusted_effort_hours": 1410.0
  },
  "forecast_vs_montecarlo_note": "The deterministic forecast applies worst-credible-case assumptions: 100% of predicted spillover and full blocker velocity reduction. Monte Carlo samples the full uncertainty range: spillover between 0-100% of predicted and blocker impact between 0% and the maximum estimated value. The on-time probability reflects how often optimistic scenarios occur. The delay figure reflects the pessimistic single-point estimate. Both are correct — they answer different questions."
}
```

### 3. Additional verified values
- Total remaining effort hours:
  - `raw_remaining_effort_hours` = 722.0
  - `remaining_effort_hours` (top-level forecast field) = 1410.0
  - `forecast_adjusted_effort_hours` = 1410.0
- Expected delay in days: `expected_delay_days` = 157.41
- Risk classification: `overall_risk_level` = `HIGH` from the risk engine in [final/demo_ready/step_6/backend/app/engines/risk_engine.py](final/demo_ready/step_6/backend/app/engines/risk_engine.py)
- Monte Carlo on-time probability (if available): 0.2835, which is 28.35% (risk band `CRITICAL` from the Monte Carlo result)

## Task 2 — Cross-check against existing pitch deck claims

- `EXPECTED DELAY`: deck says 157 days, current validated run says 157.41 days — MATCH
- `SPILLOVER PENALTY HOURS`: deck says 688h, current validated run says 688.0h — MATCH
- `ON-TIME PROBABILITY`: deck says 27%, current validated run says 28.35% — MISMATCH
- `REMAINING EFFORT HOURS`: deck says 722h, current validated run says 1410.0h for top-level `remaining_effort_hours` (with `raw_remaining_effort_hours` = 722.0h) — MISMATCH
- `RISK CLASSIFICATION`: deck says HIGH, current validated run says HIGH — MATCH

## Task 3 — Inventory the dashboard for screenshots

### 1. Frontend routes/pages currently implemented
- The app is not using a multi-page router. The entry point in [final/demo_ready/step_6/frontend/src/main.jsx](final/demo_ready/step_6/frontend/src/main.jsx) renders a single React component: `SprintWhispererDashboard`.
- The dashboard itself is a single long page with anchored sections inside [final/demo_ready/step_6/frontend/src/SprintWhispererDashboard.jsx](final/demo_ready/step_6/frontend/src/SprintWhispererDashboard.jsx).
- There are no separate route definitions like `/dashboard`, `/risk`, `/forecast`, etc.

### 2. Local screenshot URL
- Dev server URL for the main dashboard: `http://localhost:5173/`
- Because the app is a single-page dashboard, the real screenshot target is the root route `/`.

### 3. Data consistency notes
- The dashboard pulls live API data from `/api/forecast`, `/api/risk`, `/api/recommendations`, `/api/monte-carlo`, and `/api/metrics` in [final/demo_ready/step_6/frontend/src/SprintWhispererDashboard.jsx](final/demo_ready/step_6/frontend/src/SprintWhispererDashboard.jsx).
- The page appears populated when those APIs return data, but the screen can look inconsistent if a viewer expects the deck’s 722h number without realizing the code distinguishes between `raw_remaining_effort_hours` and top-level `remaining_effort_hours`.

## Task 4 — Plain-English translation for non-technical judges

1. If spillover penalty hours exceed remaining effort hours, it means the forecast is saying the extra work created by carryover is larger than the work that is still left to do today.
2. The `delay_breakdown` fields show exactly which parts of the schedule are pushing the finish date later, instead of only showing one overall late bar.

## Task 5 — Competitive differentiation check

The clearest existing repo note is in [final/instructions_final.txt](final/instructions_final.txt), which says:
> “Existing tools such as Jira, Azure DevOps, Excel, and Power BI mostly show: What happened. Sprint Whisperer shows: What will happen; What should we do about it.”

I did not find another explicit repo-wide comparison text that goes beyond that statement.
