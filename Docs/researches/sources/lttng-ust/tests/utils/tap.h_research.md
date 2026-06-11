# Research: sources/lttng-ust/tests/utils/tap.h

Source group: `group-007377-dae9a9663905`
Grouped report: `Docs/researches/groups/group-007377-dae9a9663905_research.md`

## `sources/lttng-ust/tests/utils/tap.h`
- Purpose: public macro/prototype layer for the C TAP library.
- Important symbols: `ok`, `ok1`, `pass`, `fail`, `skip_start`/`skip_end`; format-checked prototypes for `_gen_result`, `diag`, `skip`, `todo_start`; `plan_*` and `exit_status`.
- Dependencies/integration: relies on GNU or C99 variadic macros; uses GCC/Clang `__attribute__((format(...)))` and `noreturn`; intended to be included by C test sources that link against `tap.c`.
- Risks/study notes: macro signatures differ between GNU and plain C99 branches; `skip_start` expands to control-flow with `continue`, so it must be used inside loops.
