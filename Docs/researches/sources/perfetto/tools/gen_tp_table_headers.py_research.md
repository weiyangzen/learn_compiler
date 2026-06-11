# Research: sources/perfetto/tools/gen_tp_table_headers.py

Source group: `group-007570-35c778ef802e`
Grouped report: `Docs/researches/groups/group-007570-35c778ef802e_research.md`

## `sources/perfetto/tools/gen_tp_table_headers.py`
Purpose: code generator turning Python table schema modules into C++ headers plus forward-declaration headers and an aggregated `all_tables_fwd.h`. Important symbols are `Header` dataclass, suffix constants, conversion helpers from module path to import/header paths, dependency discovery via `find_table_deps`, and serializers `serialize_header`/`serialize_fwd_header`. Dependencies are trace-processor table parsing/serialization utilities and a path convention around `/src`. Integration role: build-time schema-to-C++ generator central to table definitions and the global `AllTables` variant/type count. Risks: path munging is complex and partly heuristic (`rfind(os.sep + 'src')`), so nonstandard paths could misbehave; generator correctness is effectively ABI-relevant for table class declarations.
