# Research: sources/lttng-modules/include/instrumentation/syscalls/arm-64-syscalls_integers.h

Source group: `group-007298-ff573701329d`
Grouped report: `Docs/researches/groups/group-007298-ff573701329d_research.md`

## `sources/lttng-modules/include/instrumentation/syscalls/arm-64-syscalls_integers.h`
Purpose: auto-generated ARM64 syscall instrumentation header for integer-only or scalar-dominant syscalls, generated from Linux 6.0.7 metadata. Like the ARM32 pointer header, it emits either tracepoint definitions or syscall table entries depending on `CREATE_SYSCALL_TABLE`.

Important symbols/configuration:
- `SC_ENTER` introduces a dual-shape API for no-argument syscalls. With `SC_ENTER`, the file defines a shared `syscalls_noargs` event class and per-syscall instances; without it, it defines ordinary exit-side events carrying `ret`.
- `SC_LTTNG_TRACEPOINT_EVENT(...)` covers scalar argument syscalls; most fields use `ctf_integer(...)` with `sc_in`/`sc_inout`.
- `TRACE_SYSCALL_TABLE(...)` binds names to ARM64 syscall numbers and arities; no-arg syscalls in the `SC_ENTER` path map to `syscalls_noargs`.
- Includes `arm-64-syscalls_integers_override.h` and `syscalls_integers_override.h`, with `OVERRIDE_64_*`/`OVERRIDE_TABLE_64_*` guards.

Dependencies:
- LTTng tracepoint infrastructure and Linux syscall type declarations, same pattern as the ARM32 header.
- ARM64 override header for special cases, currently `mmap`.

Integration role:
- This file is the scalar-syscall half of the ARM64 syscall tracing ABI. It contributes both trace schema and syscall-number registration for calls like `ioctl`, `prctl`, `mmap`, `kill`, `membarrier`, `pidfd_*`, and newer syscalls such as `close_range`, `memfd_secret`, `process_mrelease`, `set_mempolicy_home_node`.
- The `SC_ENTER` event-class path reduces duplication for no-argument syscalls and gives entry instrumentation a distinct schema shape from exit instrumentation.

Risks:
- Event semantics differ between `SC_ENTER` and non-`SC_ENTER` builds for no-arg syscalls; tooling must understand whether it is consuming instances of `syscalls_noargs` or standalone exit events.
- Several arguments are marked `sc_inout` even though they are scalar inputs in practice; this appears generator-driven and may blur semantic interpretation.
- As with all generated syscall-number tables, any stale generator/kernel-version mismatch could misbind ABI numbers.

Study notes:
- Start with the no-arg syscall block to understand the `SC_ENTER` specialization, then read the regular scalar events.
- ARM64 `mmap` is present here as six integers, unlike ARM32’s separate `mmap2` handling; that difference is central to cross-arch study.
- The table section is a compact ARM64 syscall index for this “integers” subset and is useful for ABI cross-checking.
