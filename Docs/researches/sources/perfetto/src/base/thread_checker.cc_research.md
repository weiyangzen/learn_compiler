# Research: sources/perfetto/src/base/thread_checker.cc

Source group: `group-007485-54b45958ec22`
Grouped report: `Docs/researches/groups/group-007485-54b45958ec22_research.md`

## `sources/perfetto/src/base/thread_checker.cc`
Implements lightweight thread-affinity checking by storing the creating thread ID and allowing explicit detach/rebind. Important symbols are `CurrentThreadId`, `CalledOnValidThread`, and `DetachFromThread`; dependencies are `pthread_self` or `GetCurrentThreadId`. Risk/study note: detached state is represented by a zero-initialized sentinel and `CalledOnValidThread` mutates state by reattaching on first use after detach.
