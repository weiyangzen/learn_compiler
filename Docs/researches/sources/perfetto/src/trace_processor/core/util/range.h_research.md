# Research: sources/perfetto/src/trace_processor/core/util/range.h

Source group: `group-007500-50c0b3b23435`
Grouped report: `Docs/researches/groups/group-007500-50c0b3b23435_research.md`

## `sources/perfetto/src/trace_processor/core/util/range.h`
Purpose: tiny half-open range type for row/index intervals. `Range` contains `b`, `e`, plus `size()` and `empty()` helpers.

Dependencies are minimal. Integration role: this is a common register/dataflow type in the interpreter and tree transformer, often representing dense row sets more cheaply than explicit spans. Risks: no invariant enforcement (`b <= e`) is built in. Study notes: many bytecodes treat `Range` as mutable filter state, so half-open semantics are assumed everywhere.
