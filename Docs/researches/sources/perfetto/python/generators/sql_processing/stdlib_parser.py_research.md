# Research: sources/perfetto/python/generators/sql_processing/stdlib_parser.py

Source group: `group-007479-e00ce31cbe88`
Grouped report: `Docs/researches/groups/group-007479-e00ce31cbe88_research.md`

## `sources/perfetto/python/generators/sql_processing/stdlib_parser.py`
Purpose: higher-level library for scanning the Perfetto SQL stdlib and formatting parsed results for multiple consumers.

Important symbols/configuration: `find_stdlib_path()`, `get_module_name()`, `parse_all_modules()`, plus formatter functions `format_entities()`, `format_docs()`, and `format_full()`. It enriches parsed docs with curated tags and data-check SQL via `stdlib_tags` and `trace_data_checks`.

Dependencies/integration: sits above `docs_parse.parse_file()`. `format_docs()` shapes JSON-like structures for doc generation; `format_entities()` supports dependency/entity checks; `format_full()` exposes raw SQL plus summary counts.

Risks/study notes: filtering is regex-based on relative paths, and invalid regexes become `ValueError`. `format_docs()` embeds policy choices like summary sentence extraction and table/column reference parsing from `long_type`. It imports `python.perfetto.trace_data_checks`, which is not shown here, so data-check semantics are external.
