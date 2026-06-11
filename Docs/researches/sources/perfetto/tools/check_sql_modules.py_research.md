# Research: sources/perfetto/tools/check_sql_modules.py

Source group: `group-007570-35c778ef802e`
Grouped report: `Docs/researches/groups/group-007570-35c778ef802e_research.md`

## `sources/perfetto/tools/check_sql_modules.py`
Purpose: large stdlib validation tool for Perfetto SQL modules, combining banned-pattern checks, include/dependency analysis, module tag validation, and top-level public package policy enforcement. Important symbols include `ModuleInfo`, `extract_referenced_entities`, `check_includes`, `check_tags`, `check_orphaned_tags`, `check_invalid_tags`, `check_nested_tag_parents`, `check_new_packages`, and `ALLOWED_TOPLEVEL_PUBLIC_PACKAGES`. Dependencies are stdlib parser/formatter utilities, tag metadata (`MODULE_TAGS`, `VALID_TAGS`), and heavy regex analysis of SQL source. Integration role: this is key source-of-truth linting for stdlib hygiene, dependency declarations, and documentation metadata readiness. Risks: entity extraction is heuristic and regex-based, so false positives/negatives are explicitly possible; include checking exempts/preloads `prelude` semantics and may not capture dynamic SQL references. Study by separating parser-backed checks from regex-backed reference analysis.
