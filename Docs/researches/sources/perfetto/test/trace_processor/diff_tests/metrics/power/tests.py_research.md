# Research: sources/perfetto/test/trace_processor/diff_tests/metrics/power/tests.py

Source group: `group-007563-4c3f8b92ff88`
Grouped report: `Docs/researches/groups/group-007563-4c3f8b92ff88_research.md`

## `sources/perfetto/test/trace_processor/diff_tests/metrics/power/tests.py`
Purpose: query-oriented test for Android P-state helper after running `android/p_state.sql`. Important symbols: `P_STATE_OVER_INTERVAL(2579596465618, 2579606465618)` and trace `cpu_counters.pb`. Dependencies/integration: exercises metric-defined SQL functions/tables rather than a final proto metric. Risks/study notes: interval query API is part of the contract here; changes to helper function signature or interval semantics will surface here.
