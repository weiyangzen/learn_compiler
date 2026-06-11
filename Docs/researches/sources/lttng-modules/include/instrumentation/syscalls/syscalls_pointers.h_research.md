# Research: sources/lttng-modules/include/instrumentation/syscalls/syscalls_pointers.h

Source group: `group-007301-c52c4a4e7495`
Grouped report: `Docs/researches/groups/group-007301-c52c4a4e7495_research.md`

## `sources/lttng-modules/include/instrumentation/syscalls/syscalls_pointers.h`
- Purpose: architecture selector for pointer-bearing syscall trace headers.
- Important symbols/config: same config-based fan-out pattern as `syscalls_integers.h`, with `CONFIG_PPC` selecting `powerpc-32-syscalls_pointers.h`, etc.
- Dependencies: per-architecture generated pointer headers.
- Integration role: common include shim so the build picks the correct pointer-syscall ABI description without call sites needing arch-specific paths.
- Risks/study notes: like the integer selector, it assumes mutually exclusive architecture configuration at build time.
