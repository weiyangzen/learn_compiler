# Research: sources/perfetto/test/trace_processor/diff_tests/stdlib/linux/cpu.py

Source group: `group-007568-cf3506f4c982`
Grouped report: `Docs/researches/groups/group-007568-cf3506f4c982_research.md`

## `sources/perfetto/test/trace_processor/diff_tests/stdlib/linux/cpu.py`
- Purpose/integration: high-level Linux CPU stdlib coverage across `linux.cpu.utilization.system/process/thread/slice`, `linux.cpu.frequency`, `linux.cpu.idle`, `linux.cpu.idle_stats`, and `linux.cpu.idle_time_in_state`; validates per-second tables, interval functions, per-CPU/thread/process cycle accounting, and synthetic idle-state math.
- Risks/study notes: floating-point and duration goldens are sensitive to implementation changes; several tests deliberately preserve `NULL` cycle/frequency outputs when sched runtime exists without frequency coverage, which is an important compatibility point.
