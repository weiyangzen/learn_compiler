# Research: sources/lttng-modules/src/lttng-syscalls-exit-compat-table.c

Source group: `group-007308-be8d16c6f383`
Grouped report: `Docs/researches/groups/group-007308-be8d16c6f383_research.md`

## `sources/lttng-modules/src/lttng-syscalls-exit-compat-table.c`
Purpose: generates compat syscall-exit tracepoint declarations and number-to-entry mapping.

Important symbols/configuration: prefixes events with `compat_syscall_exit_`; `TP_PROBE_CB` becomes `syscall_exit_event_probe`; exported table is `compat_sc_exit_table`.

Dependencies: same syscall header generation path as the entry tables.

Integration role: compat ABI exit-event lookup for syscall tracing.

Risks: same macro brittleness; exit argument-selection macros differ from entry (`sc_out`, `sc_inout`, `sc_exit`), so mistakes change payload shape.

Study notes: the key difference from entry generation is field selection and callback function.
