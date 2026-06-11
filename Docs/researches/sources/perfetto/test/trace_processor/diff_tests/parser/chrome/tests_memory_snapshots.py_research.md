# Research: sources/perfetto/test/trace_processor/diff_tests/parser/chrome/tests_memory_snapshots.py

Source group: `group-007564-d1913545e32a`
Grouped report: `Docs/researches/groups/group-007564-d1913545e32a_research.md`

## `sources/perfetto/test/trace_processor/diff_tests/parser/chrome/tests_memory_snapshots.py`
Purpose: end-to-end validation for Chrome memory snapshot import tables and attached smaps data. Important tables are `memory_snapshot`, `process_memory_snapshot`, `memory_snapshot_node`, `memory_snapshot_edge`, `profiler_smaps`, and `args` joined to node arg sets. Dependencies are a real `chrome_memory_snapshot.pftrace` fixture plus external golden `.out` files. Study note: most assertions are delegated to golden files, so understanding regressions here usually requires reading the matching `.out` artifacts.
