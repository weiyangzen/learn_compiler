# Research: sources/lttng-modules/include/instrumentation/syscalls/syscalls_integers.h

Source group: `group-007301-c52c4a4e7495`
Grouped report: `Docs/researches/groups/group-007301-c52c4a4e7495_research.md`

## `sources/lttng-modules/include/instrumentation/syscalls/syscalls_integers.h`
- Purpose: architecture selector for integer-only syscall trace headers.
- Important symbols/config: preprocessor gating on `CONFIG_X86_64`, `CONFIG_X86_32`, `CONFIG_ARM`, `CONFIG_PPC`, `CONFIG_CPU_MIPS32`, and `CONFIG_ARM64`.
- Dependencies: directly includes per-arch generated integer headers such as `x86-64-syscalls_integers.h` and `powerpc-32-syscalls_integers.h`.
- Integration role: central include point used by the syscall instrumentation layer to pull in the correct ABI-specific integer syscall set at build time.
- Risks/study notes: multiple architecture config symbols being simultaneously defined would include multiple ABI headers into one TU; the build system presumably prevents that, but the header itself does not enforce exclusivity.
