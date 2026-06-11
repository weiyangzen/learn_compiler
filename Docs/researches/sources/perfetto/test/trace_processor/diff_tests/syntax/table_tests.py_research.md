# Research: sources/perfetto/test/trace_processor/diff_tests/syntax/table_tests.py

Source group: `group-007570-35c778ef802e`
Grouped report: `Docs/researches/groups/group-007570-35c778ef802e_research.md`

## `sources/perfetto/test/trace_processor/diff_tests/syntax/table_tests.py`
Purpose: diff-test coverage for Perfetto SQL table syntax and related runtime intrinsics. Important symbols are `PerfettoTable(TestSuite)` and many `DiffTestBlueprint`s exercising `CREATE/REPLACE PERFETTO TABLE`, `perfetto_table_info`, `CREATE/DROP PERFETTO INDEX`, `RUN_METRIC`, `CREATE PERFETTO MACRO`, `DISTINCT`, `LIMIT/OFFSET`, and Winscope helper intrinsics like `__intrinsic_winscope_proto_to_args_with_defaults` and `__intrinsic_winscope_surfaceflinger_hierarchy_path`. Dependencies are the diff-test harness (`Path`, `DataPath`, `TextProto`, `Csv`) plus specific trace fixtures and stdlib/metric entrypoints. Integration role: this is contract-level regression coverage for trace processor SQL semantics, schema metadata (`col_type`, `nullable`, `sorted`), macro expansion, index behavior, and Android/Winscope proto flattening. Risks: many tests assert exact row ordering/counts and exact stringified defaults, so planner/proto-format changes can legitimately break goldens; study by grouping cases into syntax, metadata, indexing, and Winscope decoding.
