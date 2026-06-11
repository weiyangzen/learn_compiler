# Research: sources/lttng-ust/src/lib/lttng-ust-pthread-wrapper/lttng-ust-pthread.c

Source group: `group-007373-665cd8ef9c65`
Grouped report: `Docs/researches/groups/group-007373-665cd8ef9c65_research.md`

## `sources/lttng-ust/src/lib/lttng-ust-pthread-wrapper/lttng-ust-pthread.c`
Interposes `pthread_mutex_lock/trylock/unlock`, lazily resolves the real symbols with `dlsym(RTLD_NEXT, ...)`, and traces request/acquire/release points while suppressing recursion with thread-local `thread_in_trace`. Its integration role is lock-behavior instrumentation; risk/study note: symbol resolution is ad hoc and not protected by a once primitive, so initialization races are worth auditing.
