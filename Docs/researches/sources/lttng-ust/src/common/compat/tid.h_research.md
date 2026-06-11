# Research: sources/lttng-ust/src/common/compat/tid.h

Source group: `group-007369-e6d70537fddf`
Grouped report: `Docs/researches/groups/group-007369-e6d70537fddf_research.md`

## `sources/lttng-ust/src/common/compat/tid.h`
Purpose: portable `lttng_gettid()` implementation. It prefers libc `gettid()`, then raw `syscall(__NR_gettid)`, then falls back to `getpid()`. Integration role is thread identity retrieval where kernel TID matters but may not be exposed uniformly. Risk: the fallback collapses thread ID to process ID, so callers must tolerate reduced fidelity on unsupported platforms.
