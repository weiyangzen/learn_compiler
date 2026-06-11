# Research: sources/lttng-modules/include/instrumentation/syscalls/compat_syscalls_integers.h

Source group: `group-007299-84a6d4300d3f`
Grouped report: `Docs/researches/groups/group-007299-84a6d4300d3f_research.md`

## `sources/lttng-modules/include/instrumentation/syscalls/compat_syscalls_integers.h`
- Purpose: architecture selector for compat integer-syscall tracing headers on 64-bit kernels.
- Important symbols/config: preprocessor dispatch on `CONFIG_X86_64`, `CONFIG_ARM64`, and `CONFIG_PPC64`, including `x86-32-syscalls_integers.h`, `arm-32-syscalls_integers.h`, or `powerpc-32-syscalls_integers.h`.
- Dependencies/integration: this is a thin aggregation layer; it relies entirely on Kconfig symbols and the included per-arch generated headers for actual tracepoint/table content.
- Risks/study notes: there is no local include guard, so safety depends on the included files’ guards; only x86_64/arm64/ppc64 compat cases are wired here, which is useful when studying which 32-bit ABIs are supported from 64-bit builds.
