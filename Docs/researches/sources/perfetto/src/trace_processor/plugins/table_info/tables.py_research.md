# Research: sources/perfetto/src/trace_processor/plugins/table_info/tables.py

Source group: `group-007532-f976937e91cb`
Grouped report: `Docs/researches/groups/group-007532-f976937e91cb_research.md`

## `sources/perfetto/src/trace_processor/plugins/table_info/tables.py`
Purpose: generator schema for `perfetto_table_info`. Important config: hidden `table_name`, visible `name`, `col_type`, `nullable`, `sorted`; SQL name is `perfetto_table_info`. Integration role: fixes the output dataframe shape consumed by `TableInfo::Cursor`. Risks: `nullable`/`sorted` being plain integers makes callers rely on enum index conventions outside this file. Study note: only string columns are high-perf writable.
