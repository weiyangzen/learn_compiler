# Research: sources/perfetto/src/trace_processor/core/dataframe/cursor.h

Source group: `group-007498-8d5fdbc15b96`
Grouped report: `Docs/researches/groups/group-007498-8d5fdbc15b96_research.md`

## `sources/perfetto/src/trace_processor/core/dataframe/cursor.h`
- Purpose: defines the templated execution cursor over dataframe query results. It binds a compiled `QueryPlanImpl` to concrete column/index storage and exposes row iteration plus runtime-typed cell reads.
- Important symbols: `CellCallback` is the visitor interface for returned cell types; `Cursor<FilterValueFetcherImpl>` owns an `interpreter::Interpreter`, execution params, output-column offset mapping, cached storage pointers, and `pos_/end_` result iterators.
- Dependencies: `QueryPlanImpl`, dataframe `Column`/`Index`/`Storage` types, `StringPool`, and interpreter register/value APIs.
- Integration role: `Initialize` materializes plan register initializers from live columns/indexes, caches raw storage pointers, and later `Cell` decodes output row slots back into typed values, including string lookup through `StringPool`.
- Risks: `RowIndex()`/`Next()` assume `Execute` already populated `pos_`; `Cell` trusts `col_to_output_offset_` and storage type tags; nulls are encoded as `UINT32_MAX` in output slots for nullable columns; cached storage pointers can be invalidated by dataframe mutations/reallocation.
- Study notes: output rows are not direct values but per-column storage indices, with nullable columns potentially using translated indices distinct from table row indices.
