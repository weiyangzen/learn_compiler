# Research: sources/perfetto/test/trace_processor/diff_tests/parser/power/tests_battery_stats.py

Source group: `group-007565-22c47b6d85b7`
Grouped report: `Docs/researches/groups/group-007565-22c47b6d85b7_research.md`

## `sources/perfetto/test/trace_processor/diff_tests/parser/power/tests_battery_stats.py`
Test suite for battery-stats tracing marks plus enabling system properties. It emits property packets like `debug.tracing.battery_stats.screen=1`, then matching `print` counters driving track values from 1 to 0. Dependencies are generic counter parsing and Android system property import. Integration role is ensuring battery-stats tracks are created with type `battery_stats` and seeded by properties. Risk: behavior depends on property names and on synthetic `C|pid|name|value` print parsing.
