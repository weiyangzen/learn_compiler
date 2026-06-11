# Research: sources/lttng-modules/include/instrumentation/syscalls/arm-32-syscalls_pointers_override.h

Source group: `group-007298-ff573701329d`
Grouped report: `Docs/researches/groups/group-007298-ff573701329d_research.md`

## `sources/lttng-modules/include/instrumentation/syscalls/arm-32-syscalls_pointers_override.h`
Purpose: ARM32-specific override layer for the generated pointer-syscall header. It selectively disables generated entries, replaces one event definition, and injects table overrides that the generator could not express correctly by default.

Important symbols/configuration:
- `#define OVERRIDE_TABLE_32_mmap2` suppresses the generated table entry for `mmap2`; no replacement is visible in this file, so some other source must supply it.
- `CONFIG_UID16` gates legacy 16-bit UID/GID syscall support. When `CONFIG_UID16` is absent, `OVERRIDE_32_*` or `OVERRIDE_TABLE_32_*` disables instrumentation/table emission for `getgroups16`, `setgroups16`, `lchown16`, `getresuid16`, `getresgid16`, `chown16`.
- `OVERRIDE_32_pipe` replaces the generated `pipe` event with one that records `fildes` as `ctf_user_array(int, ..., 2)` rather than as a single integer pointer.
- In table mode, `OVERRIDE_TABLE_32_execve` and `OVERRIDE_TABLE_32_clone` provide explicit `TRACE_SYSCALL_TABLE(...)` entries.

Dependencies:
- Consumed by `arm-32-syscalls_pointers.h`.
- Relies on LTTng macros like `SC_LTTNG_TRACEPOINT_EVENT`, `ctf_user_array`, and `TRACE_SYSCALL_TABLE`.

Integration role:
- This file is the escape hatch for ABI quirks and config-sensitive omissions. The `pipe` override is especially important because it changes trace payload semantics from “pointer value” to “two returned FDs”.
- The `CONFIG_UID16` guards keep unsupported legacy syscalls from being exposed when the kernel config omits them.

Risks:
- `OVERRIDE_TABLE_32_mmap2` without a visible local replacement means correctness depends on another file; if absent, the syscall would silently disappear from the table.
- Override headers must stay synchronized with generator output and kernel config assumptions; stale overrides could mask newly generated correct definitions.
- The manual table entries for `execve` and `clone` duplicate generated information and can drift if syscall numbering or naming changes.

Study notes:
- This file is the clearest example of intended customization points in the syscall instrumentation system.
- The `pipe` override shows when LTTng chooses to decode user memory contents rather than only logging an address.
- The `CONFIG_UID16` branches matter when studying portability across ARM kernel configurations.
