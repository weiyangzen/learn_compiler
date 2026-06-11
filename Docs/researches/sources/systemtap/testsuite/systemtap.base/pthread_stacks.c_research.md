# Research: sources/systemtap/testsuite/systemtap.base/pthread_stacks.c

Source group: `group-007667-467508a2a240`
Grouped report: `Docs/researches/groups/group-007667-467508a2a240_research.md`

## `sources/systemtap/testsuite/systemtap.base/pthread_stacks.c`
- Multithreaded fixture that optionally sets thread stack size and reports one observed stack size.
- Important symbols: `print_it`, `pthread_once` guard `printed_p`, configurable thread count/stack size, and `pthread_getattr_np`.
- Integration role: tests thread stack discovery and behavior under many threads/custom stacks.
- Risks/study notes: Linux-specific `pthread_getattr_np`; code tolerates `EAGAIN` after many threads.
