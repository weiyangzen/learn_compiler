# Research: sources/perfetto/python/generators/trace_processor_table/public.py

Source group: `group-007479-e00ce31cbe88`
Grouped report: `Docs/researches/groups/group-007479-e00ce31cbe88_research.md`

## `sources/perfetto/python/generators/trace_processor_table/public.py`
Purpose: public Python API for declaring C++ trace-processor tables and columns before code generation.

Important symbols/configuration: declarative dataclasses/enums: `ColumnFlag`, `SqlAccess`, `CppAccess`, `CppAccessDuration`, `Column`, `ColumnDoc`, `TableDoc`, `WrappingSqlView`, `Table`, and concrete `CppColumnType` subclasses (`CppInt64`, `CppString`, `CppOptional`, `CppTableId`, `Alias`, etc.).

Dependencies/integration: upstream input model for `trace_processor_table.util` and `serialize.py`, which convert these declarations into generated C++ headers.

Risks/study notes: many performance/ABI-relevant semantics are encoded here as flags/access modes, not inferred later. `Alias` columns are metadata-only re-exports and need special handling in generators. `use_legacy_table_backend` is a migration escape hatch that generators still honor.
