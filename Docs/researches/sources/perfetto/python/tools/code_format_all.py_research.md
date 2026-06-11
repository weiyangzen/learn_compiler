# Research: sources/perfetto/python/tools/code_format_all.py

Source group: `group-007481-30638ebdba30`
Grouped report: `Docs/researches/groups/group-007481-30638ebdba30_research.md`

## `sources/perfetto/python/tools/code_format_all.py`
Purpose: top-level formatter aggregator.

Important symbols/configuration: assembles `ClangFormat`, `GnFormat`, `Yapf`, `SyntaqliteFmt`, `RustFormat`, and `UI_CODE_FORMATTERS`, then delegates to `run_code_formatters`.

Dependencies/integration: thin orchestrator across sibling formatter modules.

Risks/study notes: behavior is inherited from `code_format_utils`; this file itself contains no filtering logic.
