# Research: sources/perfetto/test/trace_processor/diff_tests/parser/power/tests_voltage_and_scaling.py

Source group: `group-007565-22c47b6d85b7`
Grouped report: `Docs/researches/groups/group-007565-22c47b6d85b7_research.md`

## `sources/perfetto/test/trace_processor/diff_tests/parser/power/tests_voltage_and_scaling.py`
Power-related suite for DVFS metrics, wakelock slices, suspend/resume latency slices, and suspend-period aggregation into the `android_batt` metric. Dependencies are metric outputs plus generic `slice`/`track` querying on synthetic/textproto fixtures. Integration role is a mixed parser+metric regression surface for power-state analysis. Risk: several tests validate derived higher-level interpretations, so parser changes may fail metrics indirectly rather than via raw rows.
