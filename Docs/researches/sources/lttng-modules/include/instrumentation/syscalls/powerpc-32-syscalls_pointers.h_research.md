# Research: sources/lttng-modules/include/instrumentation/syscalls/powerpc-32-syscalls_pointers.h

Source group: `group-007301-c52c4a4e7495`
Grouped report: `Docs/researches/groups/group-007301-c52c4a4e7495_research.md`

## `sources/lttng-modules/include/instrumentation/syscalls/powerpc-32-syscalls_pointers.h`
- Purpose: auto-generated PowerPC 32-bit syscall trace description for pointer-bearing syscalls. In normal mode it emits `SC_LTTNG_TRACEPOINT_EVENT(...)` definitions; with `CREATE_SYSCALL_TABLE` it emits `TRACE_SYSCALL_TABLE(...)` number/arity mappings.
- Important symbols/config: `CREATE_SYSCALL_TABLE` switches between metadata generation and syscall-number table generation. `OVERRIDE_32_*` and `OVERRIDE_TABLE_32_*` let hand-written overrides replace generated entries. `sc_in`, `sc_out`, `sc_inout`, `ctf_user_string`, and `ctf_integer` encode argument direction and trace-field shape.
- Dependencies: pulls in `<lttng/tracepoint-event.h>`, `<linux/syscalls.h>`, `powerpc-32-syscalls_pointers_override.h`, and `syscalls_pointers_override.h`; `define_trace.h` is intentionally included outside the guard to instantiate trace definitions.
- Integration role: this is the PPC-specific pointer-syscall catalog selected by higher-level dispatch headers when `CONFIG_PPC` is enabled. It covers both trace event schemas and syscall ABI numbering for the PPC 32-bit ABI snapshot noted in the banner (`3.0.34`).
- Risks/study notes: as generated code, correctness depends on the generator and kernel-header vintage. Pointer/user-buffer handling is mostly shallow for many syscalls (often pointer values or direct strings, not deep structure decoding), so trace fidelity varies by syscall. Watch for mismatches between argument direction annotations and actual kernel semantics when comparing against hand-written overrides.
