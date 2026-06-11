# Research: sources/perfetto/src/trace_processor/perfetto_sql/stdlib/android/job_scheduler_states.sql

Source group: `group-007524-dd282219ae22`
Grouped report: `Docs/researches/groups/group-007524-dd282219ae22_research.md`

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/android/job_scheduler_states.sql`
Purpose: reconstructs job lifecycle/state intervals from the `scheduled_job_state_changed` statsd atom and enriches them with charging/screen context. Key symbols: `_job_states`, `_job_started`, `_charging_screen_states`, `android_job_scheduler_states`, `android_job_scheduler_with_screen_charging_states`; dependencies are `android.battery.charging_states`, `android.screen_state`, and `intervals.intersect`. Integration role: this is the richer, preferred job-scheduler surface when the atom is present, including constraints, stop reasons, and device state overlaps. Risks/study: state pairing uses `lead(...)` heuristics and filters `CANCELLED`; lossy statsd captures, duplicate job names, or malformed `job_name` parsing can distort durations and package/namespace derivation.
