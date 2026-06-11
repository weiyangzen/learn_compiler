# Research: sources/lttng-tools/m4/ax_pkg_swig.m4

Source group: `group-007313-2540db406ac8`
Grouped report: `Docs/researches/groups/group-007313-2540db406ac8_research.md`

## `sources/lttng-tools/m4/ax_pkg_swig.m4`
Purpose: finds `swig`, optionally enforces a minimum version, and exports `SWIG_LIB`. Symbols/config: `AX_PKG_SWIG`, `SWIG`, `SWIG_LIB`, manual numeric version decomposition. Depends on `AC_PATH_PROGS`, `swig -version`, `swig -swiglib`, and shell arithmetic. Integration role: enables optional/generated language bindings. Risks/study notes: version parser assumes `major.minor.patch`; if SWIG output format changes, detection fails closed.
