# Research: sources/perfetto/test/trace_processor/diff_tests/parser/power/tests_entity_state_residency.py

Source group: `group-007565-22c47b6d85b7`
Grouped report: `Docs/researches/groups/group-007565-22c47b6d85b7_research.md`

## `sources/perfetto/test/trace_processor/diff_tests/parser/power/tests_entity_state_residency.py`
Tests entity state residency counters and the stdlib view over them. One query directly inspects `counter_track`/`counter`, the other includes `android.entity_state_residency` and reads normalized `entity_name`, `state_name`, and `state_time_since_boot`. Integration role is both parser and library coverage for state-residency data. Risk: unit conversion is implicit in the stdlib view (`1` -> `1_000_000_000` ns), so parser/library mismatches could be subtle.
