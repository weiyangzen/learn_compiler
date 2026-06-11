# Research: sources/lttng-tools/m4/ax_code_coverage.m4

Source group: `group-007313-2540db406ac8`
Grouped report: `Docs/researches/groups/group-007313-2540db406ac8_research.md`

## `sources/lttng-tools/m4/ax_code_coverage.m4`
Purpose: full coverage feature toggle plus Automake rule injection for `gcov/lcov/genhtml`. Symbols/config: `AX_CODE_COVERAGE`, `_AX_CODE_COVERAGE_ENABLED`, many `CODE_COVERAGE_*` vars, `GCOV`, `LCOV`, `GENHTML`, `CODE_COVERAGE_ENABLED`. Depends on GNU make, GCC, `AX_ADD_AM_MACRO_STATIC`, and external coverage tools. Integration role: adds `check-code-coverage`/cleanup/report targets and per-target coverage flags. Risks/study notes: explicitly incompatible with non-GCC toolchains, forces `-O0 -g -fprofile-arcs -ftest-coverage`, and injects substantial Automake logic that affects top-level build behavior.
