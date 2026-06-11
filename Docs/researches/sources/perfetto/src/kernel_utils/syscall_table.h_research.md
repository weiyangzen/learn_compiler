# Research: sources/perfetto/src/kernel_utils/syscall_table.h

Source group: `group-007487-0b6f7b3d61aa`
Grouped report: `Docs/researches/groups/group-007487-0b6f7b3d61aa_research.md`

## `sources/perfetto/src/kernel_utils/syscall_table.h`
Purpose: API definition for architecture-tagged syscall tables. It also sets a capacity contract for generated tables.

Important symbols: `kMaxSyscalls = 550`, `enum class Architecture`, templated `Load<Table>()`, constructors and lookup methods. Integration role: shared public interface over the generated static data blobs. Study note: `Load` uses `static_assert` against `kMaxSyscalls`, so generated-table growth beyond that becomes a compile-time failure.
