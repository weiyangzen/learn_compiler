# Research: sources/lttng-modules/include/instrumentation/syscalls/mips-64-syscalls_integers.h

Source group: `group-007300-f9fa0f90fdd9`
Grouped report: `Docs/researches/groups/group-007300-f9fa0f90fdd9_research.md`

## `sources/lttng-modules/include/instrumentation/syscalls/mips-64-syscalls_integers.h`

Purpose: auto-generated LTTng syscall instrumentation for MIPS64 syscalls whose arguments are entirely integer/scalar-like. It emits tracepoint event declarations in normal mode and syscall-number/arity table entries when `CREATE_SYSCALL_TABLE` is defined.

Important symbols/configuration:
- `CREATE_SYSCALL_TABLE` switches between tracepoint-definition mode and table-generation mode.
- `SC_ENTER` further splits entry-side no-arg event instances from exit-side full event declarations.
- Core macros are `SC_LTTNG_TRACEPOINT_EVENT`, `SC_LTTNG_TRACEPOINT_EVENT_CLASS_NOARGS`, `SC_LTTNG_TRACEPOINT_EVENT_INSTANCE_NOARGS`, and `TRACE_SYSCALL_TABLE`.
- Per-syscall override guards (`OVERRIDE_64_*`, `OVERRIDE_TABLE_64_*`) allow replacement/suppression.
- Includes `mips-64-syscalls_integers_override.h` and shared `syscalls_integers_override.h`, then finalizes with `<lttng/define_trace.h>` outside the include guard.

Dependencies:
- `lttng/tracepoint-event.h` for tracepoint macro DSL.
- `linux/syscalls.h` for kernel syscall-related types (`uid_t`, `gid_t`, `aio_context_t`, `timer_t`, etc.).
- Local override headers for arch-specific or global corrections.

Integration role:
- Acts as generated ABI metadata for MIPS64 integer-argument syscalls.
- Table section binds syscall names to MIPS64 syscall numbers and argument counts, e.g. `close -> 6003, 1`, `mips_mmap -> 6009, 6`.
- Normal section records return values and argument directions using `sc_in`, `sc_out`, `sc_inout`.

Risks:
- Generated from “mips-64-syscalls 3.5.0”; syscall numbering/signatures can drift versus newer kernels.
- Compat/ABI-special cases (`32_*`, `n32_*`, `mips_mmap*`) are easy to mis-handle if generator assumptions no longer match kernel ABI.
- Some arguments are marked `sc_inout` for opaque scalars/pointers; trace semantics depend on these annotations being correct.

Study notes:
- No-arg syscalls are optimized through a shared `syscalls_noargs` class on entry.
- Odd syscall identifiers like `32_personality` and `32_ipc` show this file preserves kernel ABI naming rather than C-friendly wrappers.
- `ioctl`, `fcntl`, `ptrace`, and `prctl` are notable because their opaque scalar payloads are traced only as integers, not decoded structs.
