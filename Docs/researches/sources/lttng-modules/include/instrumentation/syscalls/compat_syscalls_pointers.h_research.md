# Research: sources/lttng-modules/include/instrumentation/syscalls/compat_syscalls_pointers.h

Source group: `group-007299-84a6d4300d3f`
Grouped report: `Docs/researches/groups/group-007299-84a6d4300d3f_research.md`

## `sources/lttng-modules/include/instrumentation/syscalls/compat_syscalls_pointers.h`
- Purpose: architecture selector for compat pointer-syscall tracing headers on 64-bit kernels.
- Important symbols/config: same dispatch pattern as the integer variant, keyed on `CONFIG_X86_64`, `CONFIG_ARM64`, and `CONFIG_PPC64`, but including the `*_syscalls_pointers.h` headers.
- Dependencies/integration: bridges Kconfig-selected compat ABI support to the generated per-architecture pointer syscall instrumentation.
- Risks/study notes: like the integer selector, it has no local guard and assumes child headers are idempotent; useful mainly as the entry point showing that compat tracing is split into integer and pointer halves.
