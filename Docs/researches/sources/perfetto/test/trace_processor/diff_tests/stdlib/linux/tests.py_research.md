# Research: sources/perfetto/test/trace_processor/diff_tests/stdlib/linux/tests.py

Source group: `group-007568-cf3506f4c982`
Grouped report: `Docs/researches/groups/group-007568-cf3506f4c982_research.md`

## `sources/perfetto/test/trace_processor/diff_tests/stdlib/linux/tests.py`
- Purpose/integration: integration tests for miscellaneous Linux stdlib modules: perf sample follower counters (`linux.perf.counters`), kernel-thread discovery (`linux.threads`), DSU devfreq (`linux.devfreq`), active block I/O (`linux.block_io`), and IRQ parsing/mapping (`linux.irqs`).
- Risks/study notes: these tests depend heavily on parser and trace-schema details, especially clock conversion and ftrace-derived naming; they are strong end-to-end fixtures but not exhaustive edge-case coverage for the underlying SQL.
