# Research: sources/lttng-tools/m4/ax_define_dir.m4

Source group: `group-007313-2540db406ac8`
Grouped report: `Docs/researches/groups/group-007313-2540db406ac8_research.md`

## `sources/lttng-tools/m4/ax_define_dir.m4`
Purpose: expands install directory variables and exposes them as substitutions and C defines. Symbols/config: `AX_DEFINE_DIR`, alias `AC_DEFINE_DIR`. Depends on `prefix`, `exec_prefix`, and double `eval` expansion. Integration role: older pattern for embedding configured install paths into code/build artifacts. Risks/study notes: explicitly marked obsolete by upstream; compile-time directory defines can diverge from runtime relocations.
