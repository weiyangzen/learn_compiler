# Research: sources/perfetto/python/generators/trace_processor_table/util.py

Source group: `group-007479-e00ce31cbe88`
Grouped report: `Docs/researches/groups/group-007479-e00ce31cbe88_research.md`

## `sources/perfetto/python/generators/trace_processor_table/util.py`
Purpose: parses declarative table definitions into normalized forms for serialization and dependency ordering.

Important symbols/configuration: `ParsedType`, `ParsedColumn`, `ParsedTable`, `parse_type[_with_cols]()`, `typed_column_type()`, `data_layer_type()`, `find_table_deps()`, `public_sql_name()`, `_create_implicit_columns_for_root()`, `_topological_sort_table_and_deps()`, and `parse_tables_from_modules()`.

Dependencies/integration: bridges `public.py` declarations and `serialize.py` codegen. It imports modules dynamically and expects each to export `ALL_TABLES`.

Risks/study notes: type parsing bakes in special legacy treatment for `ThreadTable` and `ProcessTable` IDs as raw `uint32_t`. Topological sorting includes dependency tables not explicitly requested, then filters output back down, which is convenient but means hidden dependency issues can surface during parse time.
