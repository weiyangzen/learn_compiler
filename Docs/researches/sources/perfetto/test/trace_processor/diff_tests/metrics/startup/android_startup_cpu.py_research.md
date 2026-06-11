# Research: sources/perfetto/test/trace_processor/diff_tests/metrics/startup/android_startup_cpu.py

Source group: `group-007563-4c3f8b92ff88`
Grouped report: `Docs/researches/groups/group-007563-4c3f8b92ff88_research.md`

## `sources/perfetto/test/trace_processor/diff_tests/metrics/startup/android_startup_cpu.py`
Purpose: synthetic CPU frequency + sched trace for `android_cpu` startup-adjacent metrics. Important symbols: `add_cpufreq` on CPUs 0 and 6, processes/threads 1..6, and sched slices moving different threads across both CPUs. Dependencies/integration: feeds `android_cpu`. Risks/study notes: track names and output are not shown here, but the fixture clearly tests per-process attribution under changing frequencies and multi-CPU execution.
