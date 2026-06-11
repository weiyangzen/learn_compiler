# Research: sources/lttng-modules/src/lttng-syscalls-entry-table.c

Source group: `group-007308-be8d16c6f383`
Grouped report: `Docs/researches/groups/group-007308-be8d16c6f383_research.md`

## `sources/lttng-modules/src/lttng-syscalls-entry-table.c`
Purpose: native syscall-entry analogue of the compat table generator.

Important symbols/configuration: prefixes events with `syscall_entry_`; exports `sc_table`; uses `syscall_entry_event_probe` callback.

Dependencies: same generation pipeline as the compat version, but includes native syscall descriptor headers.

Integration role: primary syscall-entry mapping table for native ABI tracing.

Risks: same macro-generation fragility; array indices assume syscall numbers align with included header definitions.

Study notes: compare with the compat file to see the minimal differences: naming/prefix and exported table symbol.
