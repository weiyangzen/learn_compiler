# Research: sources/perfetto/test/trace_processor/diff_tests/parser/parsing/tests_sys_stats.py

Source group: `group-007565-22c47b6d85b7`
Grouped report: `Docs/researches/groups/group-007565-22c47b6d85b7_research.md`

## `sources/perfetto/test/trace_processor/diff_tests/parser/parsing/tests_sys_stats.py`
Tests parsing of `sys_stats` packets into counters. Covered domains are cpuidle residency with dimension args, thermal zones, GPU frequency, and multi-disk delta-derived counters including throughput, amounts, flush counts, and units. Integration role is ensuring periodic system stats produce structured `counter_track` rows with stable naming and dimensions. Risk: unit conversions and delta math are implicit and easy to regress, especially disk-stat rate calculations.
