# Research: sources/lttng-modules/include/instrumentation/syscalls/mips-32-syscalls_pointers_override.h

Source group: `group-007299-84a6d4300d3f`
Grouped report: `Docs/researches/groups/group-007299-84a6d4300d3f_research.md`

## `sources/lttng-modules/include/instrumentation/syscalls/mips-32-syscalls_pointers_override.h`
- Purpose: MIPS-specific manual overrides for pointer-side syscall instrumentation, adding custom tracepoint definitions for affinity syscalls and custom table entries for `clone` and affinity rows.
- Important symbols/config: non-table branch defines `OVERRIDE_32_sched_setaffinity` and `OVERRIDE_32_sched_getaffinity` with explicit `SC_LTTNG_TRACEPOINT_EVENT` bodies; table branch defines `OVERRIDE_TABLE_32_clone`, `OVERRIDE_TABLE_32_sys_sched_setaffinity`, and `OVERRIDE_TABLE_32_sys_sched_getaffinity`.
- Dependencies/integration: included before the generated MIPS pointer header so these macros suppress or supplement generated content; the custom table rows wire syscall numbers `4120`, `4239`, and `4240`.
- Risks/study notes: `clone` is table-overridden with arity `0`, which visibly signals special ABI handling rather than normal argument extraction; the `OVERRIDE_TABLE_32_sys_*` macro names differ from the emitted tracepoint names (`sched_setaffinity`, `sched_getaffinity`), so correctness depends on the generator expecting exactly those override macro identifiers.
