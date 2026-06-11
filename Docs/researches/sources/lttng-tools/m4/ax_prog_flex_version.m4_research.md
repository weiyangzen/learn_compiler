# Research: sources/lttng-tools/m4/ax_prog_flex_version.m4

Source group: `group-007313-2540db406ac8`
Grouped report: `Docs/researches/groups/group-007313-2540db406ac8_research.md`

## `sources/lttng-tools/m4/ax_prog_flex_version.m4`
Purpose: validates `flex`/`lex` version against a minimum. Symbols/config: `AX_PROG_FLEX_VERSION`, `FLEX_VERSION`. Depends on `LEX` or fallback `FLEX`, `SED`, `GREP`, and `AX_COMPARE_VERSION`. Integration role: gates lexer regeneration. Risks/study notes: same banner-format fragility as the bison version probe.
