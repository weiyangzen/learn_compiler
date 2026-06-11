# Research: sources/perfetto/test/trace_processor/diff_tests/metrics/startup/android_startup_breakdown.py

Source group: `group-007563-4c3f8b92ff88`
Grouped report: `Docs/researches/groups/group-007563-4c3f8b92ff88_research.md`

## `sources/perfetto/test/trace_processor/diff_tests/metrics/startup/android_startup_breakdown.py`
Purpose: startup trace tailored to breakdown of start-proc, bindApplication, activity lifecycle, inflate/resources work, and dexopt-status slices. Important symbols: `to_s`, `Start proc: ...`, nested `performCreate`, `inflate`, `ResourcesManager#getResources`, `performResume`, and oat-status atrace names. Dependencies/integration: consumed by `android_startup` breakdown logic alongside `sched` and `cpufreq` samples. Risks/study notes: includes obviously inconsistent `performResume` end time (`187` before start `193`) in the visible text, so parsers/metrics must be robust to malformed slices.
