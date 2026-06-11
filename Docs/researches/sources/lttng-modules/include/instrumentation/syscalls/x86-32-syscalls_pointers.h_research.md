# Research: sources/lttng-modules/include/instrumentation/syscalls/x86-32-syscalls_pointers.h

Source group: `group-007302-785c2cbeb116`
Grouped report: `Docs/researches/groups/group-007302-785c2cbeb116_research.md`

## `sources/lttng-modules/include/instrumentation/syscalls/x86-32-syscalls_pointers.h`
Auto-generated LTTng syscall instrumentation for x86-32 syscalls whose signatures include pointer or string arguments. The file has two modes controlled by `CREATE_SYSCALL_TABLE`: the normal path emits `SC_LTTNG_TRACEPOINT_EVENT(...)` definitions, and the table path emits `TRACE_SYSCALL_TABLE(name, name, nr, argc)` mappings from syscall names to x86-32 syscall numbers and arities.

Important symbols/configuration:
- Includes `lttng/tracepoint-event.h`, `linux/syscalls.h`, `x86-32-syscalls_pointers_override.h`, and `syscalls_pointers_override.h`.
- Uses `sc_exit(...)`, `sc_in`, `sc_out`, `sc_inout`, `ctf_integer`, and `ctf_user_string` to describe trace payload direction and encoding.
- Covers both legacy ABI variants (`time32`, `old_*`, `uid16`-style syscalls) and newer additions (`io_uring_*`, `openat2`, `clone3`, `mount_setattr`, `futex_waitv`).

Integration role:
- Supplies the tracepoint declarations/definitions that LTTng’s syscall instrumentation layer binds into kernel tracing.
- The trailing `#include <lttng/define_trace.h>` finalizes trace definition generation outside the header guard, which is standard for tracepoint headers.
- The syscall table branch is ABI-relevant: each `TRACE_SYSCALL_TABLE` line hard-codes x86-32 syscall numbers.

Risks and study notes:
- This file is generated; manual edits would be clobbered and should instead go through generator inputs or override headers.
- Correctness depends on exact pointer direction/classification. Mislabeling `sc_in` vs `sc_out`, or string vs raw pointer, changes trace semantics.
- ABI drift is the main maintenance risk: syscall numbers, argument counts, and legacy/new time ABI variants must stay synchronized with the targeted kernel syscall set (`Generated from x86-32-syscalls 6.0.7`).
- Some entries intentionally log only pointer values, while string/path arguments use `ctf_user_string`; that distinction is important when auditing trace payload visibility.
