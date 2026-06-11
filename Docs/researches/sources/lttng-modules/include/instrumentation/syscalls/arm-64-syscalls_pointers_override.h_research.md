# Research: sources/lttng-modules/include/instrumentation/syscalls/arm-64-syscalls_pointers_override.h

Source group: `group-007299-84a6d4300d3f`
Grouped report: `Docs/researches/groups/group-007299-84a6d4300d3f_research.md`

## `sources/lttng-modules/include/instrumentation/syscalls/arm-64-syscalls_pointers_override.h`
- Purpose: tiny arm64 override shim; in practice it only overrides the `clone` table entry when `CREATE_SYSCALL_TABLE` is set.
- Important symbols/config: defines `OVERRIDE_TABLE_64_clone` and re-emits `TRACE_SYSCALL_TABLE(clone, clone, 220, 5)`; the non-table branch is intentionally empty.
- Dependencies/integration: included before the generic/generated arm64 pointer table so its `OVERRIDE_TABLE_*` macro suppresses the default `clone` row in the main generated header.
- Risks/study notes: the comment says “arm64 integer syscall definition override” although this is the pointers override file, which is a maintenance trap; the override currently duplicates the same `clone` mapping rather than changing it, so the value is in controlling ownership/special-casing rather than behavior visible here.
