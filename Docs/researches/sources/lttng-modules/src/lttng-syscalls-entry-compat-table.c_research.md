# Research: sources/lttng-modules/src/lttng-syscalls-entry-compat-table.c

Source group: `group-007308-be8d16c6f383`
Grouped report: `Docs/researches/groups/group-007308-be8d16c6f383_research.md`

## `sources/lttng-modules/src/lttng-syscalls-entry-compat-table.c`
Purpose: generates compat syscall-entry tracepoint declarations and lookup table entries from instrumentation headers.

Important symbols/configuration: macro remapping prefixes events with `compat_syscall_entry_`; `TP_PROBE_CB` is hijacked to `syscall_entry_event_probe`; exported table is `compat_sc_table`.

Dependencies: preprocessed syscall description headers under `instrumentation/syscalls/`, tracepoint macro framework, and `lttng-syscalls.h`.

Integration role: one of the generated metadata/data tables used by LTTng syscall instrumentation to map syscall numbers to probe functions, fields, and descriptors for compat ABI entry events.

Risks: macro-heavy code is brittle and depends on include ordering and reset headers; bugs here usually manifest as missing/incorrect generated symbols rather than readable logic errors.

Study notes: treat this as code generation in C-preprocessor form, not hand-written runtime logic.
