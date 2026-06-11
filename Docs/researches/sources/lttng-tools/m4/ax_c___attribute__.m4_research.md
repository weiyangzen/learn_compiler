# Research: sources/lttng-tools/m4/ax_c___attribute__.m4

Source group: `group-007313-2540db406ac8`
Grouped report: `Docs/researches/groups/group-007313-2540db406ac8_research.md`

## `sources/lttng-tools/m4/ax_c___attribute__.m4`
Purpose: generic Autoconf probe for compiler `__attribute__` support. Symbols/config: defines `AX_C___ATTRIBUTE__`, caches `ax_cv___attribute__`, emits `HAVE___ATTRIBUTE__`. Depends on `AC_COMPILE_IFELSE` and a tiny C program using `__attribute__((unused))`. Integration role: lets later C/C++ code guard GCC/Clang-style attributes. Risks/study notes: probe is compile-only, not feature-specific beyond basic syntax, so newer attribute forms may still need separate checks.
