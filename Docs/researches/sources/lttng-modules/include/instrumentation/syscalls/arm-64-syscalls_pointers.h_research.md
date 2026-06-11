# Research: sources/lttng-modules/include/instrumentation/syscalls/arm-64-syscalls_pointers.h

Source group: `group-007299-84a6d4300d3f`
Grouped report: `Docs/researches/groups/group-007299-84a6d4300d3f_research.md`

## `sources/lttng-modules/include/instrumentation/syscalls/arm-64-syscalls_pointers.h`
- Purpose: auto-generated arm64 syscall tracing header for pointer-bearing syscalls, split into two modes by `CREATE_SYSCALL_TABLE`: tracepoint provider definitions (`SC_LTTNG_TRACEPOINT_EVENT`) and syscall-number/arity registration (`TRACE_SYSCALL_TABLE`), generated from `arm-64-syscalls 6.0.7`.
- Important symbols/config: include guard `_TRACE_SYSCALLS_POINTERS_H`; `sc_exit(...)`, `sc_in/sc_out/sc_inout`, `ctf_integer`, `ctf_user_string`; override hooks `OVERRIDE_64_*` and `OVERRIDE_TABLE_64_*`; unconditional tail include of `<lttng/define_trace.h>` outside the guard.
- Dependencies/integration: depends on `<lttng/tracepoint-event.h>`, `<linux/syscalls.h>`, `arm-64-syscalls_pointers_override.h`, and `syscalls_pointers_override.h`; this is one half of the syscall instrumentation split, with pointer-containing syscalls here and architecture dispatch metadata in the `CREATE_SYSCALL_TABLE` branch.
- Risks/study notes: the file is generator-owned and version-pinned, so syscall numbers/signatures can drift with kernel ABI updates; pointer direction annotations are part of the trace ABI and easy to misclassify; newer syscalls (`io_uring_*`, `openat2`, `mount_setattr`, `futex_waitv`) and legacy ones coexist, so studies should compare the event definition and table row for the same syscall to confirm argument direction and arity.
