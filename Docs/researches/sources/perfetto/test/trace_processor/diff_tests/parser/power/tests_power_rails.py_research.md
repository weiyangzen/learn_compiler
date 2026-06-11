# Research: sources/perfetto/test/trace_processor/diff_tests/parser/power/tests_power_rails.py

Source group: `group-007565-22c47b6d85b7`
Grouped report: `Docs/researches/groups/group-007565-22c47b6d85b7_research.md`

## `sources/perfetto/test/trace_processor/diff_tests/parser/power/tests_power_rails.py`
Comprehensive power-rails suite. It covers stdlib `android.power_rails`, counter naming/averaging, custom clock handling, timestamp sorting via embedded rail timestamps, well-known rail name normalization to friendly names, `session_uuid` disambiguation, metadata view generation, and multi-device/machine-id remote clock sync. Dependencies are `power_rails` proto parsing, counters/tracks, `EXTRACT_ARG`, and standard library modules. Integration role is the main contract for Android power rail ingestion. Risk is high: descriptor matching by `(session_uuid, index)`, timestamp precedence, and friendly-name normalization are easy places for regressions.
