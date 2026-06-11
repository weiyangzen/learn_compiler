# Research: sources/lttng-modules/include/instrumentation/syscalls/arm-32-syscalls_integers.h

Source group: `group-007297-2c226a9bd1d3`
Grouped report: `Docs/researches/groups/group-007297-2c226a9bd1d3_research.md`

## `sources/lttng-modules/include/instrumentation/syscalls/arm-32-syscalls_integers.h`
- Purpose: auto-generated ARM 32-bit syscall tracepoint definitions and syscall-number tables for integer-only syscall arguments.
- Important symbols: `CREATE_SYSCALL_TABLE` split; `SC_ENTER` split between entry and exit probe generation; base no-arg class `syscalls_noargs`; hundreds of `SC_LTTNG_TRACEPOINT_EVENT(...)` definitions; `TRACE_SYSCALL_TABLE(...)` mappings in table mode.
- Configuration/dependencies: includes `linux/syscalls.h`, `arm-32-syscalls_integers_override.h`, and `syscalls_integers_override.h`; override macros suppress generated definitions or table entries when custom handling exists.
- Integration role: generated backbone for syscall tracing, pairing symbolic syscall names with prototypes, CTF fields, syscall numbers, and argument counts for ARM EABI-like 32-bit ABI support.
- Risks/study notes: generated code should not be hand-edited; correctness depends on override headers for exceptional ABI cases. Entry/exit macros such as `sc_exit`, `sc_in`, and `sc_inout` are assumed to be provided elsewhere.
