# Research: sources/perfetto/src/trace_processor/core/tree/tree_columns_builder.h

Source group: `group-007500-50c0b3b23435`
Grouped report: `Docs/researches/groups/group-007500-50c0b3b23435_research.md`

## `sources/perfetto/src/trace_processor/core/tree/tree_columns_builder.h`
Purpose: move-only wrapper around `RuntimeDataframeBuilder` specialized for building `TreeColumns` row-by-row. It forwards `AddRow` to the underlying builder and exposes `Build()` plus `status()`.

Dependencies: `StringPool`, runtime dataframe builder, `TreeColumns`, and status types. Integration role: simplifies tree ingestion by reusing dataframe type inference/null tracking before converting into the tree-specific representation. Risks: callers must obey the convention that columns 0 and 1 are `id` and `parent_id`; `Build()` is rvalue-only, reflecting ownership transfer. Study notes: constructor forces dense-null tracking via the underlying builder options.
