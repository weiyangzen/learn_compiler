# Research: sources/lttng-ust/src/lib/lttng-ust/futex.h

Source group: `group-007373-665cd8ef9c65`
Grouped report: `Docs/researches/groups/group-007373-665cd8ef9c65_research.md`

## `sources/lttng-ust/src/lib/lttng-ust/futex.h`
Cross-platform futex abstraction header. It chooses between Linux `syscall(__NR_futex)`, FreeBSD `_umtx_op`, Cygwin async compat, or generic compat helpers, and documents the async vs noasync contract; study note: Linux explicitly falls back to async compat on `ENOSYS` because some kernels can surface that spuriously during restart paths.
