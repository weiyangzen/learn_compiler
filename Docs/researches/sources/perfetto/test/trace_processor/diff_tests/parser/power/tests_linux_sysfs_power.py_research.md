# Research: sources/perfetto/test/trace_processor/diff_tests/parser/power/tests_linux_sysfs_power.py

Source group: `group-007565-22c47b6d85b7`
Grouped report: `Docs/researches/groups/group-007565-22c47b6d85b7_research.md`

## `sources/perfetto/test/trace_processor/diff_tests/parser/power/tests_linux_sysfs_power.py`
Linux sysfs battery-power parser tests. It validates basic battery counters, multi-battery naming, deriving charge from energy+voltage, suppressing invalid conversions when voltage is zero, and deriving power from current+voltage. Dependencies are `battery` proto packet parsing and generic `counters` view. Integration role is coverage for Linux battery telemetry ingestion and derived metrics. Risk: derived-value rounding is part of the contract here.
