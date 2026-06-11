# Research: sources/perfetto/test/trace_processor/diff_tests/parser/parsing/very_long_sched.py

Source group: `group-007565-22c47b6d85b7`
Grouped report: `Docs/researches/groups/group-007565-22c47b6d85b7_research.md`

## `sources/perfetto/test/trace_processor/diff_tests/parser/parsing/very_long_sched.py`
Synthetic trace with an extremely long sched slice, roughly one month by the numeric expression. It creates two processes, switches once at `ts=50`, then closes the run at a huge `end_ts`. Integration role is feeding the `android_trace_quality` metric for “sched slice too long” detection. Risk: the duration expression is opaque and easy to misread; it is intended to be absurdly large, not realistic.
