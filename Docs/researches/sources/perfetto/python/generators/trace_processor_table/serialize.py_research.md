# Research: sources/perfetto/python/generators/trace_processor_table/serialize.py

Source group: `group-007479-e00ce31cbe88`
Grouped report: `Docs/researches/groups/group-007479-e00ce31cbe88_research.md`

## `sources/perfetto/python/generators/trace_processor_table/serialize.py`
Purpose: emits C++ table class code from parsed table definitions.

Important symbols/configuration: `ColumnSerializer` computes per-column C++ types, dataframe storage/nullability/sort tags, cursor and row accessors, and insert expressions. `TableSerializer` assembles full class definitions plus static specs. `serialize_header()` and `serialize_fwd_header()` build include files.

Dependencies/integration: consumes `ParsedTable`/`ParsedColumn` and type parsing from `util.py`; targets Perfetto’s dataframe backend (`dataframe::CreateTypedDataframeSpec`, `TypedCursor`, etc.).

Risks/study notes: generation logic embeds many subtle storage-policy decisions, especially nullability selection and legacy no-transform ID behavior. Output correctness depends on `parse_type()` and column flags staying in sync with C++ runtime expectations. There are several performance-motivated branches for strings/IDs/optional columns that are easy to regress.
