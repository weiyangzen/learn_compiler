# Research: sources/perfetto/test/trace_processor/diff_tests/metrics/startup/android_startup_process_track.py

Source group: `group-007563-4c3f8b92ff88`
Grouped report: `Docs/researches/groups/group-007563-4c3f8b92ff88_research.md`

## `sources/perfetto/test/trace_processor/diff_tests/metrics/startup/android_startup_process_track.py`
Purpose: tests startup-to-process association across process death and restart. Important symbols: helper `add_startup(trace, ts, pid)`, `add_newtask`, `add_process_free`, first startup on PID 3 followed by free, second on PID 4. Dependencies/integration: feeds `android_startup`. Risks/study notes: validates that historical process reuse does not make one startup attach to multiple processes.
