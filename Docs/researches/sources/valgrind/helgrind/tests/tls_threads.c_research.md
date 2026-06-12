# Research: sources/valgrind/helgrind/tests/tls_threads.c

## Purpose
This test checks Helgrind's treatment of thread-local storage. Proper TLS variables should not produce false races, while deliberately sharing a pointer to another thread's TLS can produce an expected error when enabled.

## Important APIs/Data Structures
Under `HAVE_TLS`, it defines `static __thread int local`, `__thread int global`, `static __thread int badly_shared_local`, and `ptr_to_badly_shared_local` protected by a mutex for initial publication. `only_touch_stackvar` controls whether the bad sharing path runs.

## Control Flow
`main()` starts three level-1 threads. Each level-1 thread publishes a pointer to its TLS once and starts ten level-2 threads. Level-2 threads touch stack/local/global TLS and optionally dereference the shared TLS pointer when an argument is supplied.

## Dependencies
It depends on compiler TLS support, pthreads, config macros, and stdio. Without `HAVE_TLS`, a stub main prints the same start/finish messages.

## Integration Points
The Makefile distributes `tls_threads` and `tls_threads2` variants, likely to run with and without the argument that enables bad sharing.

## Risks
The bad TLS pointer can dangle when the owning thread exits and may segfault; the default test avoids that path unless requested.

## Test/Build Signals
Expected output includes `starting join in main` and `finished join in main`. No false positives should be reported for `local` or `global`; the argument-enabled variant expects an error for indirect TLS sharing.
