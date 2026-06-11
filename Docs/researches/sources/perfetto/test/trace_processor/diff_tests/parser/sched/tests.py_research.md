# Research: sources/perfetto/test/trace_processor/diff_tests/parser/sched/tests.py

Source group: `group-007566-8d2a3bddde76`
Grouped report: `Docs/researches/groups/group-007566-8d2a3bddde76_research.md`

## `sources/perfetto/test/trace_processor/diff_tests/parser/sched/tests.py`
- Purpose: parser tests for scheduler-adjacent counters: CPU frequency min/max limits and CFS util/capacity/nr_running, including `machine_id` propagation.
- Important symbols: `SchedParser(TestSuite)`, `TraceInjector(['ftrace_events'], {'machine_id': 1001})`.
- Dependencies/integration: runs the reusable SQL files against textproto and systrace fixtures.
- Risks/study notes: coverage is counter-centric, not sched-slice centric; naming and timestamp normalization are the key contracts.
