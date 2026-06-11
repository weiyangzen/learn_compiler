# Research: sources/lttng-modules/include/instrumentation/syscalls/x86-64-syscalls_pointers.h

Source group: `group-007303-6761360bc27f`
Grouped report: `Docs/researches/groups/group-007303-6761360bc27f_research.md`

## `sources/lttng-modules/include/instrumentation/syscalls/x86-64-syscalls_pointers.h`
- Auto-generated x86-64 syscall tracepoint specification for pointer-bearing syscalls, generated from `x86-64-syscalls 6.0.7`; the file explicitly says not to edit it manually.
- In the normal branch (`!CREATE_SYSCALL_TABLE`), it declares hundreds of `SC_LTTNG_TRACEPOINT_EVENT(...)` definitions. Each event classifies arguments with `sc_in`, `sc_out`, or `sc_inout`, and uses `ctf_user_string(...)` for pathname-like user strings while most other pointer arguments are emitted as typed addresses.
- It depends on `<lttng/tracepoint-event.h>`, `<linux/syscalls.h>`, plus local override headers. The override mechanism is central: `OVERRIDE_64_*` macros let hand-written variants replace auto-generated events for syscalls needing richer decoding.
- In the `CREATE_SYSCALL_TABLE` branch, it emits `TRACE_SYSCALL_TABLE(name, name, nr, argc)` entries that bind syscall names to syscall numbers and argument counts. This is the ABI-facing dispatch table that must stay aligned with the kernel syscall numbering.
- Integration detail: `#include <lttng/define_trace.h>` is intentionally outside the include guard so the tracepoint machinery can reread the header and instantiate generated probes.
- Risks/study notes: because the file is generated from a specific syscall list version, kernel drift is the main maintenance risk. Also, most pointer fields only record pointer values, not pointed-to contents, so higher-fidelity decoding is only available where overrides exist.
