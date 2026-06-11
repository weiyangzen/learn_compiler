# Research: sources/perfetto/python/generators/sql_processing/stdlib_tags.py

Source group: `group-007479-e00ce31cbe88`
Grouped report: `Docs/researches/groups/group-007479-e00ce31cbe88_research.md`

## `sources/perfetto/python/generators/sql_processing/stdlib_tags.py`
Purpose: curated metadata tables for stdlib module discovery and documentation ranking.

Important symbols/configuration: `VALID_TAGS`, large `MODULE_TAGS` mapping, `_validate_tags()` import-time validator, `TABLE_IMPORTANCE`, and lookup helpers `get_tags()`, `get_all_unique_tags()`, `get_table_importance()`.

Dependencies/integration: used by `stdlib_parser.format_docs()` to annotate modules/tables. Import-time validation fails fast if tag curation is inconsistent.

Risks/study notes: this is manually maintained policy data, so staleness is the primary risk. Because `_validate_tags()` runs at import time, a single invalid entry breaks all tooling that imports the module.
