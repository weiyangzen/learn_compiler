# Research: sources/perfetto/python/generators/sql_processing/utils.py

Source group: `group-007479-e00ce31cbe88`
Grouped report: `Docs/researches/groups/group-007479-e00ce31cbe88_research.md`

## `sources/perfetto/python/generators/sql_processing/utils.py`
Purpose: regex definitions and validation helpers for parsing and linting Perfetto SQL stdlib modules.

Important symbols/configuration: object-type regex patterns (`CREATE_*`, `INCLUDE_PATTERN`, `ARG_DEFINITION_PATTERN`), `ObjKind`, allowlists/prefix policies (`ALLOWED_PREFIXES`, `OBJECT_NAME_ALLOWLIST`, `CREATE_TABLE_ALLOWLIST`), type allowlists, and checks like `check_banned_words`, `check_banned_create_table_as`, `check_banned_patterns`.

Dependencies/integration: core utility module used by both doc extraction/parsing and SQL linting.

Risks/study notes: parsing is regex-backed rather than grammar-backed, which keeps tooling lightweight but can mis-handle edge-case SQL formatting. `match_pattern()` stores match groups rather than the match object itself, so downstream code must know positional group layouts exactly.
