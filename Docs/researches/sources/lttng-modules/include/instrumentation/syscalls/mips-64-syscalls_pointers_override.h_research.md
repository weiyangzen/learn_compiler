# Research: sources/lttng-modules/include/instrumentation/syscalls/mips-64-syscalls_pointers_override.h

Source group: `group-007300-f9fa0f90fdd9`
Grouped report: `Docs/researches/groups/group-007300-f9fa0f90fdd9_research.md`

## `sources/lttng-modules/include/instrumentation/syscalls/mips-64-syscalls_pointers_override.h`

Purpose: MIPS64 pointer-syscall override file with one active table-only customization.

Important symbols/configuration:
- In normal tracepoint mode it defines nothing.
- Under `CREATE_SYSCALL_TABLE`, it defines `OVERRIDE_TABLE_64_sys_clone` and emits `TRACE_SYSCALL_TABLE(clone, clone, 5055, 0)`.

Dependencies:
- Consumed by `mips-64-syscalls_pointers.h`.
- Relies on `TRACE_SYSCALL_TABLE` being available from the including context.

Integration role:
- Adds a `clone` syscall table mapping that is not present in the generated pointer header body.
- Because only table mode is overridden, there is no custom tracepoint event declaration here for `clone`; this file only affects table registration.

Risks:
- The override macro name is `OVERRIDE_TABLE_64_sys_clone`, while the emitted table entry is for `clone`; this asymmetry is intentional here but easy to misread.
- `clone` is declared with arity `0` in the table entry, which is unusual for the syscall ABI and suggests special handling elsewhere; if surrounding code expects real argument count metadata, this entry deserves scrutiny.

Study notes:
- This is a concrete example of why the override headers must be read alongside the generated headers; otherwise the syscall table view is incomplete.
