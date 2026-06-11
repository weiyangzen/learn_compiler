# Research: sources/lttng-modules/include/wrapper/syscall.h

Source group: `group-007304-952e099d24af`
Grouped report: `Docs/researches/groups/group-007304-952e099d24af_research.md`

## `sources/lttng-modules/include/wrapper/syscall.h`
Syscall argument extraction compatibility wrapper. It exposes a uniform `lttng_syscall_get_arguments()` over kernels that changed the `syscall_get_arguments` signature.
Important symbols are `LTTNG_SYSCALL_NR_ARGS` and the wrapper function/macro. Integration role is probe support for syscall tracing.
