# Research: sources/perfetto/src/kernel_utils/syscall_table.cc

Source group: `group-007487-0b6f7b3d61aa`
Grouped report: `Docs/researches/groups/group-007487-0b6f7b3d61aa_research.md`

## `sources/perfetto/src/kernel_utils/syscall_table.cc`
Purpose: runtime accessor for architecture-specific syscall name tables generated into `syscall_table_generated.h`. It chooses the correct static table and provides lookup by name or ID.

Important symbols: constructor switch over `Architecture`, `ArchFromString`, `FromCurrentArch`, `GetByName`, `GetById`. `FromCurrentArch` uses `uname().machine` only on Linux/Android; `GetByName` is linear scan across offsets, while `GetById` is O(1).

Dependencies: build-config OS guards, `<sys/utsname.h>` on Linux-like systems, generated table header. Integration role: utility for decoding syscall numeric IDs into names in trace-processing or analysis code. Risks/study notes: `GetByName` is intentionally simple but potentially costly if used heavily; unknown architectures produce an empty table rather than erroring.
