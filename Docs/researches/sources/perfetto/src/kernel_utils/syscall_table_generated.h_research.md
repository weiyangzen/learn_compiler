# Research: sources/perfetto/src/kernel_utils/syscall_table_generated.h

Source group: `group-007487-0b6f7b3d61aa`
Grouped report: `Docs/researches/groups/group-007487-0b6f7b3d61aa_research.md`

## `sources/perfetto/src/kernel_utils/syscall_table_generated.h`
Purpose: generated static data file containing the packed syscall name string table and per-architecture offset arrays. It is the data backing `SyscallTable`.

Important structure: `kAllSyscalllNames` is one NUL-delimited concatenated string blob; structs `SyscallTable_arm64`, `SyscallTable_arm32`, `SyscallTable_x86`, and `SyscallTable_x86_64` expose `names` and `offsets[]`. Zero offsets mark missing/unimplemented IDs for a given arch, and offsets index into the shared string blob.

Dependencies: `stdint.h`, `syscall_table.h`. Integration role: compile-time metadata replacing dynamic parsing or platform headers. Risks/study notes: file size is large and mechanically generated; there is a visible typo in `kAllSyscalllNames` (triple `l`) but it is internal and harmless unless external code references the symbol name directly.
