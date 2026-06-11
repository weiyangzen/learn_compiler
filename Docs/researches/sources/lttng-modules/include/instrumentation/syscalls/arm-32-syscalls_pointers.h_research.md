# Research: sources/lttng-modules/include/instrumentation/syscalls/arm-32-syscalls_pointers.h

Source group: `group-007298-ff573701329d`
Grouped report: `Docs/researches/groups/group-007298-ff573701329d_research.md`

## `sources/lttng-modules/include/instrumentation/syscalls/arm-32-syscalls_pointers.h`
Purpose: auto-generated ARM 32-bit syscall instrumentation header for pointer-bearing syscalls in LTTng modules, generated from Linux 6.0.7 metadata. It serves two build roles behind `#ifndef CREATE_SYSCALL_TABLE`: tracepoint event declarations/definitions in the normal path, and syscall-number table entries in the `CREATE_SYSCALL_TABLE` path.

Important symbols/configuration:
- `SC_LTTNG_TRACEPOINT_EVENT(...)` defines one tracepoint per syscall, typically capturing `ret` plus pointer/string arguments with direction markers such as `sc_in`, `sc_out`, and `sc_inout`.
- `TRACE_SYSCALL_TABLE(name, abi_name, nr, nargs)` binds tracepoints to ARM EABI syscall numbers and arities.
- Includes `arm-32-syscalls_pointers_override.h` and `syscalls_pointers_override.h`; each event/table entry is guarded by `OVERRIDE_32_*` or `OVERRIDE_TABLE_32_*`.
- Uses `ctf_user_string(...)` for user pointers expected to be strings and `ctf_integer(type, ...)` for raw scalar/pointer values.

Dependencies:
- LTTng tracepoint machinery via `<lttng/tracepoint-event.h>` and `<lttng/define_trace.h>`.
- Kernel syscall/type declarations via `<linux/syscalls.h>`.
- Override headers that can suppress or replace generated definitions.

Integration role:
- This is the main generated ABI map for ARM32 pointer syscalls. Runtime trace decoding depends on the event field layout here, while syscall dispatch depends on the table section’s hardcoded syscall numbers.
- The header spans legacy time32 syscalls and newer interfaces (`io_uring_*`, `openat2`, `clone3`, `landlock_*`, `mount_setattr`, `futex_waitv`), so it bridges old and new ARM32 kernel ABI surface.

Risks:
- Because it is generated, hand edits would be lost and should instead go into override headers.
- Raw pointer capture is common; many fields log addresses rather than dereferenced structures, so trace usefulness depends on separate decoding support.
- Misclassified directions exist as generated policy choices; e.g. some entries use `sc_inout` where a human might expect stricter `in`/`out`, so consumers should not overinterpret those tags.
- Syscall number mismatches would be severe: they would attach the wrong tracepoint to the wrong ABI slot.

Study notes:
- Compare a syscall’s event definition and its `TRACE_SYSCALL_TABLE` entry together; the former defines payload shape, the latter defines ABI binding.
- The split between `ctf_user_string` and plain pointer integers is the key signal for whether LTTng intends to read user memory or just log an address.
- The `*_time32` and non-`*_time32` pairs show how 32-bit compat time ABI evolution is represented.
