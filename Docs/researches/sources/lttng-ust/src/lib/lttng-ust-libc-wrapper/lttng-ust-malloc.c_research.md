# Research: sources/lttng-ust/src/lib/lttng-ust-libc-wrapper/lttng-ust-malloc.c

Source group: `group-007373-665cd8ef9c65`
Grouped report: `Docs/researches/groups/group-007373-665cd8ef9c65_research.md`

## `sources/lttng-ust/src/lib/lttng-ust-libc-wrapper/lttng-ust-malloc.c`
Allocator interposition layer that resolves real libc allocators lazily, avoids recursion with an `initial-exec` TLS guard plus a static bootstrap allocator, and emits tracepoints for `malloc/free/calloc/realloc/memalign/posix_memalign`. Important symbols are `cur_alloc`, `static_calloc_buf`, `lookup_all_symbols()`, and `lttng_ust_libc_wrapper_malloc_ctor()`; risk/study note: bootstrap allocation exhaustion aborts the process, and the static `posix_memalign` path returns `0` even on invalid alignment, which is only acceptable because it is an internal bootstrap fallback.
