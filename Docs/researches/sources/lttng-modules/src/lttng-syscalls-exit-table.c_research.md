# Research: sources/lttng-modules/src/lttng-syscalls-exit-table.c

Source group: `group-007308-be8d16c6f383`
Grouped report: `Docs/researches/groups/group-007308-be8d16c6f383_research.md`

## `sources/lttng-modules/src/lttng-syscalls-exit-table.c`
Purpose: native syscall-exit table generator.

Important symbols/configuration: prefixes `syscall_exit_`; exports `sc_exit_table`; binds `syscall_exit_event_probe`.

Dependencies: native syscall instrumentation headers and LTTng tracepoint codegen macros.

Integration role: native ABI exit-event number mapping for syscall instrumentation.

Risks: same as the other syscall table files; since the table is `static const` internally and then wrapped in exported `sc_exit_table`, symbol naming matters.

Study notes: another preprocessor-driven generated table, best understood alongside the entry/native and compat variants.
