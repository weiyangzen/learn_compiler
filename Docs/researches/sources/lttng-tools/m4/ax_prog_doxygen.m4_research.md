# Research: sources/lttng-tools/m4/ax_prog_doxygen.m4

Source group: `group-007313-2540db406ac8`
Grouped report: `Docs/researches/groups/group-007313-2540db406ac8_research.md`

## `sources/lttng-tools/m4/ax_prog_doxygen.m4`
Purpose: large Doxygen feature/configuration framework that emits tool checks, env substitutions, and Automake rules. Symbols/config: `DX_*_FEATURE`, `DX_INIT_DOXYGEN`, `DX_RULES`, `DX_ENV`, many `DX_FLAG_*` toggles. Depends on many external tools (`doxygen`, `perl`, `dot`, `latex`, `pdflatex`, etc.) and automake substitutions. Integration role: owns documentation build targets and cleanup lists. Risks/study notes: high complexity, many cross-feature dependencies, and rule generation is difficult to debug when a single tool is missing.
