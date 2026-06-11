# Research: sources/perfetto/src/trace_processor/core/tree/propagate_spec.h

Source group: `group-007500-50c0b3b23435`
Grouped report: `Docs/researches/groups/group-007500-50c0b3b23435_research.md`

## `sources/perfetto/src/trace_processor/core/tree/propagate_spec.h`
Purpose: declares `PropagateSpec` and the parser. The struct is minimal: aggregate op plus source/output column names.

Dependencies: `tree_types.h` and `StatusOr`. Integration role: type bridge between textual configuration and tree propagation planning. Risks are low. Study notes: aliases `perfetto::trace_processor::tree` to `core::tree`, suggesting intended public-ish consumption outside the core namespace.
