# Research: sources/lttng-modules/include/instrumentation/syscalls/arm-64-syscalls_integers_override.h

Source group: `group-007298-ff573701329d`
Grouped report: `Docs/researches/groups/group-007298-ff573701329d_research.md`

## `sources/lttng-modules/include/instrumentation/syscalls/arm-64-syscalls_integers_override.h`
Purpose: minimal ARM64 override header for the integer-syscall generator output. It mostly acts as a placeholder, with one explicit table override for `mmap`.

Important symbols/configuration:
- Comment states this is a placeholder for ARM64 integer syscall overrides.
- In table mode only, `OVERRIDE_TABLE_64_mmap` suppresses the generated `mmap` table entry and immediately re-emits `TRACE_SYSCALL_TABLE(mmap, mmap, 222, 6)` manually.

Dependencies:
- Included by `arm-64-syscalls_integers.h`.
- Uses only `TRACE_SYSCALL_TABLE(...)` from LTTng’s syscall instrumentation macros.

Integration role:
- Keeps an override hook active for ARM64 `mmap` table emission, likely to preserve an explicit customization point or historical workaround even though the replacement matches the visible generated entry exactly.

Risks:
- Since the replacement appears identical to the generated form, the override may be legacy scaffolding; if the generator changes, this manual duplicate could become stale or unnecessary.
- The file offers no non-table override path, so any future event-shape fix would need new definitions here.

Study notes:
- This file is useful mainly as evidence of the override mechanism, not of complex logic.
- The exact duplication for `mmap` suggests maintainers considered that syscall special enough to reserve a manual override path even on ARM64.
