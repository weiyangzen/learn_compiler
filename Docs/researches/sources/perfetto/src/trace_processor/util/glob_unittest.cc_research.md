# Research: sources/perfetto/src/trace_processor/util/glob_unittest.cc

Source group: `group-007540-9ae7e3e09fa3`
Grouped report: `Docs/researches/groups/group-007540-9ae7e3e09fa3_research.md`

## `sources/perfetto/src/trace_processor/util/glob_unittest.cc`
Purpose: broad behavioral test suite for glob syntax: empty patterns, star placement, `?`, character classes, inversion, literal `[`/`]`/`-`, and mixed complex expressions. Integration role: defines compatibility expectations with SQLite-like glob semantics and protects the segment-based matcher from regressions. Study note: tests emphasize semantic coverage rather than performance or malformed-pattern diagnostics.
