# Research: sources/perfetto/test/trace_processor/diff_tests/stdlib/android/startups_tests.py

Source group: `group-007567-7f3c6b260b49`
Grouped report: `Docs/researches/groups/group-007567-7f3c6b260b49_research.md`

## `sources/perfetto/test/trace_processor/diff_tests/stdlib/android/startups_tests.py`
Purpose: regression coverage for Android startup and startup-display stdlib modules across SDK eras.

- `Startups(TestSuite)` exercises `android.startup.startups`, `android.startup.time_to_display`, and `android.startup.startup_breakdowns`.
- Uses paired traces for API 31 and pre-29 (`maxsdk28`) behavior to validate `startup_type` classification (`hot`, `warm`, `cold`, or `NULL` when unavailable).
- Time-to-display tests validate `android_startup_time_to_display` output columns including TTID/TTFD frame IDs and associated `upid`.
- `test_android_startup_breakdown` checks opinionated duration grouping by `reason` from `android_startup_opinionated_breakdown`.
- Dependencies: mostly `DataPath` traces and SQL module includes.
- Integration role: protects version-specific startup heuristics and frame-to-startup joins.
- Risks: trace-derived IDs and exact duration buckets are sensitive to upstream module tuning; failures may reflect heuristic changes rather than parser bugs.
- Study note: the split between “startup rows”, “time to display”, and “breakdowns” mirrors the module layering.
