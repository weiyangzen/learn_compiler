# Research: sources/lttng-modules/include/instrumentation/syscalls/powerpc-32-syscalls_integers.h

Source group: `group-007300-f9fa0f90fdd9`
Grouped report: `Docs/researches/groups/group-007300-f9fa0f90fdd9_research.md`

## `sources/lttng-modules/include/instrumentation/syscalls/powerpc-32-syscalls_integers.h`

Purpose: auto-generated LTTng instrumentation for 32-bit PowerPC scalar/integer syscalls, with both tracepoint declarations and syscall table output.

Important symbols/configuration:
- Same architecture as the MIPS headers: `CREATE_SYSCALL_TABLE` toggles mode, `SC_ENTER` distinguishes entry no-arg instances from exit event definitions.
- Includes `powerpc-32-syscalls_integers_override.h` plus shared `syscalls_integers_override.h`.
- Uses the same override pattern (`OVERRIDE_32_*`, `OVERRIDE_TABLE_32_*`).
- Table entries encode PowerPC syscall numbers and argument counts, e.g. `exit -> 1,1`, `socket -> 326,3`, `setns -> 350,2`.

Dependencies:
- `lttng/tracepoint-event.h`, `linux/syscalls.h`, and the override headers.
- Kernel types include `uid_t`, `gid_t`, `aio_context_t`, `timer_t`, `__sighandler_t`, `off_t`, and others.

Integration role:
- Provides the PowerPC 32-bit scalar syscall half of the instrumentation ABI.
- Handles classic syscalls plus newer ones like `eventfd2`, `dup3`, `setns`, and PowerPC-specific override cases supplied by the companion override header.

Risks:
- Generated from “powerpc-32-syscalls 3.0.34”; this is older than the MIPS generator version and more likely to lag kernel syscall evolution.
- Formatting noise in a few `#endif` lines is harmless to preprocessing but suggests generator output is not curated for readability.
- PowerPC syscall ABI subtleties are partly externalized into overrides, so this file alone is not the whole truth for `mmap`-family handling.

Study notes:
- No-arg syscall factoring mirrors the MIPS file, so the tracing framework is architecture-uniform even when syscall numbers differ completely.
- `fcntl64`, `signal`, and `keyctl` show that legacy and newer ABIs coexist in the same generated surface.
- Read this file together with its override header for PowerPC-specific argument reconstruction.
