# Research: sources/lttng-modules/src/lttng-syscalls-enum.c

Source group: `group-007308-be8d16c6f383`
Grouped report: `Docs/researches/groups/group-007308-be8d16c6f383_research.md`

## `sources/lttng-modules/src/lttng-syscalls-enum.c`
Purpose: emits only enum type definitions used by syscall tracepoints.

Important symbols/configuration: neutralizes tracepoint event/class macros, defines `LTTNG_TRACEPOINT_TYPE_DEFINE_EXPORT`, and keeps `SC_LTTNG_TRACEPOINT_ENUM`.

Dependencies: syscall instrumentation headers and core tracepoint enum macros.

Integration role: centralizes generated enum type export so entry/exit table generators do not each instantiate them redundantly.

Risks: entirely preprocessor-driven; accidental macro drift against the syscall headers would silently change exported enum definitions.

Study notes: this is a build artifact source more than runtime code.
