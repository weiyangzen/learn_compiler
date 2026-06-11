# Research: sources/lttng-tools/m4/ax_compare_version.m4

Source group: `group-007313-2540db406ac8`
Grouped report: `Docs/researches/groups/group-007313-2540db406ac8_research.md`

## `sources/lttng-tools/m4/ax_compare_version.m4`
Purpose: compares dotted version strings in configure logic. Symbols/config: `AX_COMPARE_VERSION`, shell vars `A`, `B`, `ax_compare_version`. Depends on `AC_PROG_AWK`, `sed`, `sort`, and M4-time operator selection. Integration role: reusable version gate used by tool-version probes. Risks/study notes: normalizes by zero-padding numeric chunks to 4 digits, so unusual version schemes may compare unexpectedly; error handling is warnings, not hard failure.
