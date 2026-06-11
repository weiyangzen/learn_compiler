# Research: sources/perfetto/src/trace_processor/plugins/ancestor/tables.py

Source group: `group-007529-a193fe8a0faf`
Grouped report: `Docs/researches/groups/group-007529-a193fe8a0faf_research.md`

## `sources/perfetto/src/trace_processor/plugins/ancestor/tables.py`
Declares two generated helper tables: `SliceSubsetTable` mirroring selected slice columns and `AncestorStackProfileCallsiteTable` for callsite ancestry. Important configuration is `add_implicit_column=False`, explicit sorted `id` columns, and `READ_AND_HIGH_PERF_WRITE` on copied optional/string fields. Integration role is schema generation for plugin-returned dataframes; risk is schema drift versus the row-construction code in `ancestor.cc`.
