# Research: sources/valgrind/helgrind/tests/annotate_hbefore.c

## Purpose
This test demonstrates a custom synchronization primitive that Helgrind cannot infer by itself. It uses explicit `ANNOTATE_HAPPENS_BEFORE` and `ANNOTATE_HAPPENS_AFTER` client requests to show that two writes to `shared_var` are ordered even though the ordering is implemented with a hand-written atomic word increment and polling loop.

## Important APIs/Data Structures
The key local type is `UWord`, with architecture-specific `do_acasW()` compare-and-swap implementations and `atomic_incW()` retry logic. Helgrind APIs are `ANNOTATE_HAPPENS_BEFORE()` and `ANNOTATE_HAPPENS_AFTER()`. Test state is `shared_var`, a `UWord` synchronization word, and two pthread worker functions.

## Control Flow
`main()` creates two threads over the same `UWord`. `thread_fn2()` waits for the word to change, then applies `ANNOTATE_HAPPENS_AFTER` before writing `shared_var`. `thread_fn1()` delays, writes `shared_var`, calls `ANNOTATE_HAPPENS_BEFORE`, then increments the word atomically so the waiter can continue.

## Dependencies
The file depends on pthreads, `nanosleep`, assertions, and Valgrind's `helgrind.h`. It contains inline assembly for many Valgrind guest architectures, so compiler/architecture macro coverage is central to building it.

## Integration Points
`Makefile.am` compiles it as `annotate_hbefore` and assigns platform-specific CFLAGS. It exercises Helgrind's annotation client-request handling and architecture-specific recognition of atomic instructions.

## Risks
The custom CAS routines assume natural `UWord` alignment. Missing or incorrect assembly for a target architecture can break the build or make the test non-atomic. Timing delays are intended to stabilize scheduling but still depend on thread progress.

## Test/Build Signals
The expected signal is no race report for `shared_var` when run under Helgrind. Build failures point to unsupported architecture macros or inline-assembly constraints.
