# Research: sources/perfetto/src/trace_processor/core/tree/BUILD.gn

Source group: `group-007500-50c0b3b23435`
Grouped report: `Docs/researches/groups/group-007500-50c0b3b23435_research.md`

## `sources/perfetto/src/trace_processor/core/tree/BUILD.gn`
Purpose: GN target for tree transformation support. The `tree` source set bundles propagate-spec parsing, tree column storage/building, and `TreeTransformer`, depending on common/dataframe/interpreter/util code and owned SQL values.

Integration role: exposes tree-specific dataframe transformation machinery as a separate core module. Risks: direct dependency on interpreter means tree logic is tightly coupled to bytecode implementation details. Study notes: the build file makes the architectural split clear: tree handling is a consumer of interpreter infrastructure, not part of the interpreter target itself.
