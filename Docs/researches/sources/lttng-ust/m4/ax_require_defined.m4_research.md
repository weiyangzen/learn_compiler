# Research: sources/lttng-ust/m4/ax_require_defined.m4

Source group: `group-007369-e6d70537fddf`
Grouped report: `Docs/researches/groups/group-007369-e6d70537fddf_research.md`

## `sources/lttng-ust/m4/ax_require_defined.m4`
Purpose: fail early if another M4 macro is missing. `AX_REQUIRE_DEFINED` is a pure M4 guard around `m4_ifndef(..., m4_fatal(...))`. Integration role is defensive infrastructure for optional imported archive macros. Study note: unlike `AC_REQUIRE`, it checks existence only and does not expand the dependency.
