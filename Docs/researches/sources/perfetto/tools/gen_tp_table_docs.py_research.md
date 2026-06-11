# Research: sources/perfetto/tools/gen_tp_table_docs.py

Source group: `group-007570-35c778ef802e`
Grouped report: `Docs/researches/groups/group-007570-35c778ef802e_research.md`

## `sources/perfetto/tools/gen_tp_table_docs.py`
Purpose: generate JSON documentation for trace processor C++ table definitions exposed to SQL. Important symbols are `gen_json_for_column`, type parsing through `util.parse_type_with_cols`, skipping implicit id/type columns and hidden columns, and deriving join metadata from `ColumnDoc.joinable` or referenced id-table types. Dependencies are `python.generators.trace_processor_table` public/util APIs and module parsing from input Python files. Integration role: documentation bridge from Python-authored table schemas to external JSON docs. Risks: output depends on rich doc metadata being present and correctly typed; unknown doc object types raise exceptions immediately.
