# Research: sources/lttng-modules/include/instrumentation/syscalls/x86-64-syscalls_integers.h

Source group: `group-007302-785c2cbeb116`
Grouped report: `Docs/researches/groups/group-007302-785c2cbeb116_research.md`

## `sources/lttng-modules/include/instrumentation/syscalls/x86-64-syscalls_integers.h`
Auto-generated LTTng syscall instrumentation for x86-64 syscalls whose visible payload here is zero-argument or integer/scalar-only arguments. Like the x86-32 header, it splits between tracepoint-definition mode and syscall-table mode via `CREATE_SYSCALL_TABLE`.

Important symbols/configuration:
- Includes `lttng/tracepoint-event.h`, `linux/syscalls.h`, `x86-64-syscalls_integers_override.h`, and `syscalls_integers_override.h`.
- `SC_ENTER` changes how no-argument syscalls are declared:
  - entry side uses `SC_LTTNG_TRACEPOINT_EVENT_CLASS_NOARGS` plus `SC_LTTNG_TRACEPOINT_EVENT_INSTANCE_NOARGS`;
  - non-`SC_ENTER` path emits concrete exit events carrying only `ret`.
- Non-noarg syscalls use `SC_LTTNG_TRACEPOINT_EVENT(...)` with scalar fields marked by `sc_in`/`sc_inout`.
- The table branch mirrors this split, using `TRACE_SYSCALL_TABLE(syscalls_noargs, ..., nr, 0)` for noarg entry events and ordinary table rows otherwise.

Integration role:
- Provides the x86-64 integer/noarg portion of the syscall trace ABI: trace names, field layouts, and syscall-number-to-event bindings.
- The syscall table entries are kernel-ABI sensitive and include both old staples (`close`, `mmap`, `ioctl`) and newer syscalls (`fsmount`, `pidfd_open`, `close_range`, `memfd_secret`, `process_mrelease`, `set_mempolicy_home_node`).

Risks and study notes:
- As generated code, it is large and repetitive by design; review should focus on macro patterns, syscall numbering, and argument-direction metadata rather than formatting.
- The `SC_ENTER` split means the same header supports distinct entry/exit instrumentation builds; consumers must understand which build mode is active when interpreting trace schemas.
- `sc_inout` on scalar arguments often signals semantically overloaded values or ABI-sensitive arguments rather than literal mutable memory; those cases deserve attention during schema audits.
- Because only integer/noarg forms appear here, cross-file consistency with other syscall-category headers is critical even though those files are not shown.
