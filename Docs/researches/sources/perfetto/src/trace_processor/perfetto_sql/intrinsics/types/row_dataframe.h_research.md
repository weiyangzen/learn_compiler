# Research: sources/perfetto/src/trace_processor/perfetto_sql/intrinsics/types/row_dataframe.h

Source group: `group-007522-a7e9975f8977`
Grouped report: `Docs/researches/groups/group-007522-a7e9975f8977_research.md`

## `sources/perfetto/src/trace_processor/perfetto_sql/intrinsics/types/row_dataframe.h`
- Purpose: row-major table-like carrier between SQL and C++ with optional O(1) row lookup by id.
- Important symbols: `column_names`, `id_to_cell_index`, `cells`, `id_column_index`; helper methods `RowForId`, `FindColumnWithName`, `size`.
- Dependencies: `array.h`, `value.h`, STL algorithms/optional.
- Integration role: generic interchange format for intrinsic/table implementations that need structured row access without full table abstractions.
- Risks/study notes: `RowForId` assumes `id_to_cell_index[id]` is valid and that `cells` are densely row-major; `size()` divides by `column_names.size()`, so empty schemas would be problematic unless prevented by callers.
