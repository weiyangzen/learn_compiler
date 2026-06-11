# Research: sources/lttng-modules/include/instrumentation/syscalls/mips-64-syscalls_pointers.h

Source group: `group-007300-f9fa0f90fdd9`
Grouped report: `Docs/researches/groups/group-007300-f9fa0f90fdd9_research.md`

## `sources/lttng-modules/include/instrumentation/syscalls/mips-64-syscalls_pointers.h`

Purpose: auto-generated LTTng instrumentation for MIPS64 syscalls with pointer, string, buffer, or mixed pointer/scalar arguments. Like the integer file, it also emits syscall table entries under `CREATE_SYSCALL_TABLE`.

Important symbols/configuration:
- Same dual-mode structure: tracepoint definitions by default, `TRACE_SYSCALL_TABLE` mappings in table mode.
- Uses `ctf_user_string` for user-visible path/string arguments and `ctf_integer(type *, ...)` for raw pointer capture.
- Direction annotations matter here: `sc_in`, `sc_out`, `sc_inout` distinguish input pointers, output buffers, and mutable buffers.
- Override guards are `OVERRIDE_64_*` and `OVERRIDE_TABLE_64_*`.
- Includes `mips-64-syscalls_pointers_override.h` and shared `syscalls_pointers_override.h`.

Dependencies:
- `lttng/tracepoint-event.h` and `linux/syscalls.h`.
- Many kernel ABI types appear directly: `struct stat`, `sigset_t`, `struct timeval`, `struct msghdr`, `compat_*` types, `struct epoll_event`, `struct iovec`, etc.

Integration role:
- Captures filesystem, signal, IPC, socket, timer, AIO, and compat syscalls whose semantics depend on pointer arguments.
- Table mode maps names to concrete MIPS64 syscall numbers and arities, e.g. `open -> 6002, 3`, `epoll_wait -> 6209, 4`, `prlimit64 -> 6302, 4`.
- Complements the integer header to cover the rest of the syscall ABI surface.

Risks:
- Pointer direction annotations are the correctness-critical part; a wrong `sc_out`/`sc_in` choice changes trace meaning.
- Some pointers are traced as raw addresses instead of dereferenced payloads; useful for ABI accounting, but limited for semantic inspection.
- Compat syscalls (`32_*`) and legacy structs (`olduname`, `oldold_utsname`, `linux_dirent`) make this header especially sensitive to ABI layout assumptions.
- `sys_clone` is absent here by default and only appears via override, so readers must check the override header to see the full table.

Study notes:
- Strings are selectively promoted to `ctf_user_string`; many other pointers remain raw typed addresses, likely to avoid unsafe or expensive dereference logic in generated code.
- The table section is extensive and effectively doubles as an arch-specific syscall ABI manifest.
- Comparing this file with the integer header is the main way to see how the generator partitions syscall signatures.
