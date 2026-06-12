# Research: sources/valgrind/helgrind/tests/annotate_rwlock.c

## Purpose
This test implements a busy-wait reader-writer lock and annotates it so Helgrind treats the custom lock as a real rwlock. It verifies that a non-pthread synchronization abstraction can protect shared reads and writes without false race reports.

## Important APIs/Data Structures
`rwlock_t` stores a spin flag plus `writer_count` and `reader_count`. The wrapper functions are `rwlock_init`, `rwlock_destroy`, `rwlock_rdlock`, `rwlock_wrlock`, and `rwlock_unlock`. Helgrind APIs are `ANNOTATE_RWLOCK_CREATE`, `ANNOTATE_RWLOCK_DESTROY`, `ANNOTATE_RWLOCK_ACQUIRED`, and `ANNOTATE_RWLOCK_RELEASED`.

## Control Flow
`main()` initializes one global custom rwlock and creates ten threads. Each `thread_func()` repeatedly takes a read lock to read `s_counter`, unlocks, takes a write lock to increment it, and unlocks. At the end `main()` joins the threads, destroys the annotated lock, and prints completion.

## Dependencies
The file requires pthreads, `sched_yield` or Darwin `usleep`, Valgrind `helgrind.h`, `config.h`, and `HAVE_BUILTIN_ATOMIC` because it uses GCC `__sync_*` atomics.

## Integration Points
`Makefile.am` builds this test only when built-in atomics are available. It verifies Helgrind client-request support for custom rwlock lifecycle and reader-versus-writer ownership modeling.

## Risks
The busy-wait implementation is intentionally simple and may be unfair. Incorrect annotation placement would hide or invent races. Because the lock internals use raw atomic counters, Helgrind must ignore the internal synchronization noise and focus on the annotated high-level lock.

## Test/Build Signals
The main runtime signal is `Finished.` on stderr with no Helgrind race diagnostics for `s_counter`. Build failure with the explicit preprocessor error means the compiler lacks required atomic builtins.
