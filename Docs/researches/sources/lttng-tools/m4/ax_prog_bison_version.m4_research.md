# Research: sources/lttng-tools/m4/ax_prog_bison_version.m4

Source group: `group-007313-2540db406ac8`
Grouped report: `Docs/researches/groups/group-007313-2540db406ac8_research.md`

## `sources/lttng-tools/m4/ax_prog_bison_version.m4`
Purpose: validates `bison`/`yacc` version against a minimum. Symbols/config: `AX_PROG_BISON_VERSION`, `BISON_VERSION`. Depends on `YACC` or fallback `BISON`, `SED`, `GREP`, and `AX_COMPARE_VERSION`. Integration role: protects grammar-generation steps from old parser generators. Risks/study notes: output parsing is regex-based and tied to GNU Bison banner format.
