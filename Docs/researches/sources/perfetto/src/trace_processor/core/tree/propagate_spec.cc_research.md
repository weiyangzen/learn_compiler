# Research: sources/perfetto/src/trace_processor/core/tree/propagate_spec.cc

Source group: `group-007500-50c0b3b23435`
Grouped report: `Docs/researches/groups/group-007500-50c0b3b23435_research.md`

## `sources/perfetto/src/trace_processor/core/tree/propagate_spec.cc`
Purpose: parses user-facing propagate specs of the form `AGG(source_col) AS output_col`. `ParsePropagateSpec` trims input, case-normalizes aggregate names, validates parentheses and `AS` token boundaries, maps aggregate names to `PropagateAggOp`, and returns structured `PropagateSpec` or detailed error status.

Dependencies: `status`, `StatusOr`, and string utilities. Integration role: converts textual propagation configuration into the typed specs later consumed by `TreeTransformer::PropagateDown`. Risks: `AS` detection is simple substring search with whitespace checks, so unusual quoting/identifiers are not supported here; only `SUM/MIN/MAX/FIRST/LAST` are accepted. Study notes: error messages are explicit and suitable for surfacing to users.
