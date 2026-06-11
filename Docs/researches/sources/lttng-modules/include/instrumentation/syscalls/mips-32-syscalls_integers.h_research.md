# Research: sources/lttng-modules/include/instrumentation/syscalls/mips-32-syscalls_integers.h

Source group: `group-007299-84a6d4300d3f`
Grouped report: `Docs/researches/groups/group-007299-84a6d4300d3f_research.md`

## `sources/lttng-modules/include/instrumentation/syscalls/mips-32-syscalls_integers.h`
- Purpose: auto-generated MIPS 32-bit integer-syscall trace definitions and syscall table metadata, generated from `mips-32-syscalls 3.18.0`.
- Important symbols/config: dual-mode `CREATE_SYSCALL_TABLE`; additional `SC_ENTER` split, where no-argument entry probes use `SC_LTTNG_TRACEPOINT_EVENT_CLASS_NOARGS`/`INSTANCE_NOARGS`, while exit-side or non-entry probes use `SC_LTTNG_TRACEPOINT_EVENT`; override hooks are `OVERRIDE_32_*` and `OVERRIDE_TABLE_32_*`.
- Dependencies/integration: includes `<lttng/tracepoint-event.h>`, `<linux/syscalls.h>`, `mips-32-syscalls_integers_override.h`, and `syscalls_integers_override.h`; pairs with the MIPS pointer header to cover the full syscall surface, with integer-only syscalls living here.
- Risks/study notes: the generated syscall numbers are MIPS-o32 specific and old enough to be kernel-version-sensitive; the `SC_ENTER`/non-`SC_ENTER` bifurcation means entry and exit instrumentation differ structurally; studying this file is best done by tracking one syscall across its event definition and its `TRACE_SYSCALL_TABLE` row to see number/arity coupling.
