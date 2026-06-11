# Research: sources/lttng-modules/include/instrumentation/syscalls/mips-64-syscalls_integers_override.h

Source group: `group-007300-f9fa0f90fdd9`
Grouped report: `Docs/researches/groups/group-007300-f9fa0f90fdd9_research.md`

## `sources/lttng-modules/include/instrumentation/syscalls/mips-64-syscalls_integers_override.h`

Purpose: arch-specific override hook file for MIPS64 integer syscall instrumentation.

Important symbols/configuration:
- Contains only comments; no `OVERRIDE_*` or `OVERRIDE_TABLE_*` definitions are active.
- Intended as a customization point for replacing generated declarations.

Dependencies:
- Consumed by `mips-64-syscalls_integers.h`.

Integration role:
- Current behavior is a no-op placeholder, so the generated integer syscall definitions/tables are used unchanged.

Risks:
- Because it is empty, any MIPS64 integer syscall quirks must be handled elsewhere or remain uncorrected.
- Future manual edits here would directly alter generated behavior, so divergence from generator output can become hard to audit.

Study notes:
- The file explicitly documents its role as a placeholder, which makes the override mechanism part of the architecture even when unused.
