# Research: sources/perfetto/gn/perfetto_tp_tables.gni

Source group: `group-007460-516e89ee64dd`
Grouped report: `Docs/researches/groups/group-007460-516e89ee64dd_research.md`

## `sources/perfetto/gn/perfetto_tp_tables.gni`
Generates trace-processor table headers from Python table definitions using `gen_tp_table_headers.py`, with optional docs generation. Important outputs are `all_tables_fwd.h` and per-source `_fwd.h`/`_py.h` headers, plus a config exporting `root_gen_dir` as an include path. Integration role is schema/codegen plumbing for the trace processor; main risk is generator dependency correctness and source list drift.
