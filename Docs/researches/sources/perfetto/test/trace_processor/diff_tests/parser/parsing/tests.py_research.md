# Research: sources/perfetto/test/trace_processor/diff_tests/parser/parsing/tests.py

Source group: `group-007565-22c47b6d85b7`
Grouped report: `Docs/researches/groups/group-007565-22c47b6d85b7_research.md`

## `sources/perfetto/test/trace_processor/diff_tests/parser/parsing/tests.py`
Primary general parsing diff-test suite. It spans sched parsing, raw ftrace rendering, counters, LMK/OOM events, Android logs, package metadata, flow events, triggers, chrome metadata, CPU info, remote clock sync, blocked reasons, JSON timing/nesting corner cases, binder metrics, statsd atoms, MDSS tracing marks, stats tables, and machine-id variants. Dependencies are extensive: diff-test harness utilities (`Path`, `DataPath`, `Metric`, `TextProto`, `Json`, `TraceInjector`) and many SQL helpers/files under the same directory. Integration role is the central cross-domain regression harness for parser behavior that does not fit narrower folders. Risk is high because this file locks many legacy behaviors, uses stringly-typed track names, and mixes parser correctness with metric outputs and metadata formatting. Study note: use it as the index of “core parser contracts,” then drill into the referenced helper files/fixtures.
