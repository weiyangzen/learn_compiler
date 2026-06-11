# Research: sources/perfetto/src/kernel_utils/syscall_table_unittest.cc

Source group: `group-007488-f99ee87c6b49`
Grouped report: `Docs/researches/groups/group-007488-f99ee87c6b49_research.md`

## `sources/perfetto/src/kernel_utils/syscall_table_unittest.cc`
- Purpose: architecture-specific regression tests for `SyscallTable`, validating both ID→name and name→ID lookup behavior for `kArm64`, `kArm32`, `kX86_64`, and `kX86`.
- Important symbols: `SyscallTable`, `Architecture`, `kMaxSyscalls`, `GetById`, `GetByName`. Tests explicitly check missing entries returning `nullptr` or `std::nullopt`, and x86_64 duplicate-name handling (`sys_pwritev2` at IDs 328 and 547, name lookup resolving to 328).
- Dependencies/integration: depends on `src/kernel_utils/syscall_table.h` and gtest; this is the observable contract for the generated/static syscall tables used elsewhere in kernel event decoding.
- Risks/study notes: empty-string slots on x86_64 (`335`, `511`) are semantically distinct from `nullptr` missing slots; callers must not conflate “reserved/blank” with “out of range”.
