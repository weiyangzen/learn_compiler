# Research: sources/perfetto/python/tools/code_format_sql.py

Source group: `group-007481-30638ebdba30`
Grouped report: `Docs/researches/groups/group-007481-30638ebdba30_research.md`

## `sources/perfetto/python/tools/code_format_sql.py`
Purpose: SQL formatter wrapper around the `syntaqlite` formatter plus a generated Perfetto dialect library.

Important symbols/configuration: `IGNORE_DIRS` skips diff tests, metrics SQL, and copied Chrome stdlib. `_resolve_out_dir()` uses `$OUT` or generates `out/presubmits` with GN if needed. `SyntaqliteFmt.run_formatter()` builds `perfetto_fmt_dialect` with ninja, locates platform-specific shared library, then runs `syntaqlite fmt`.

Dependencies/integration: couples formatting to build artifacts, GN, ninja, and the repo’s custom SQL dialect.

Risks/study notes: formatting can fail due to missing build tools even when SQL files are syntactically fine. The dialect build step keeps formatter semantics aligned with parser grammar.
