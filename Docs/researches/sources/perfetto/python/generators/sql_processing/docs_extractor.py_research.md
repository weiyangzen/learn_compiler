# Research: sources/perfetto/python/generators/sql_processing/docs_extractor.py

Source group: `group-007479-e00ce31cbe88`
Grouped report: `Docs/researches/groups/group-007479-e00ce31cbe88_research.md`

## `sources/perfetto/python/generators/sql_processing/docs_extractor.py`
Purpose: extracts doc-comment blocks attached to SQL objects from raw stdlib SQL text.

Important symbols/configuration: `DocsExtractor.extract()` runs `_extract_for_kind()` over tables/views, functions, table functions, macros, and includes. Each result is an `Extract` with `obj_kind`, regex match groups, and accumulated comment text.

Dependencies/integration: relies on regex helpers from `sql_processing.utils` (`PATTERN_BY_KIND`, `match_pattern`, `extract_comment`) and feeds `docs_parse.py`.

Risks/study notes: extraction is purely comment-adjacent and syntax-regex driven; it does not validate semantic SQL structure. `_extract_from_comment()` keeps stripped comment text with newline separators but currently ignores the local `stripped` variable, so formatting cleanup is minimal.
