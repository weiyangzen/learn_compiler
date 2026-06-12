# Research: sources/valgrind/memcheck/tests/amd64-freebsd/reallocarray.c

## Purpose
FreeBSD amd64 regression test for Memcheck replacement/interposition behavior around `reallocarray`, including leak accounting, zero-size behavior, allocation failure, and multiplication-overflow failure.

## Important APIs/Data Structures
`pi` tracks the active allocation, `newpi` captures failed reallocations, and `VALGRIND_DO_LEAK_CHECK`, `VALGRIND_DO_ADDED_LEAK_CHECK`, and `VALGRIND_DO_CHANGED_LEAK_CHECK` create leak-report checkpoints. Uses `SIZE_MAX`, `errno`, `ENOMEM`, `assert`, and `free`.

## Control Flow
The program starts with a baseline leak check, allocates 10 integers, checks reachability, exercises zero-sized member-count and element-size cases (FreeBSD zero-size `reallocarray` keeps a one-byte allocation reachable), reallocates normally, checks huge allocation failure preserving the original block, checks overflow failure, frees, and validates leak deltas after each phase.

## Dependencies
Depends on libc `reallocarray`, Memcheck client leak-check requests, and platform-specific allocation semantics.

## Integration Points
Built by the FreeBSD amd64 test Makefile and associated with `reallocarray.vgtest`/`.stderr.exp` where available or under `HAVE_REALLOCARRAY` on Linux.

## Risks
Zero-size realloc semantics are platform-specific and encoded into assertions. Very large sizes assume failure with `ENOMEM`; allocator or overcommit behavior changes could affect this.

## Test/Build Signals
Passing signal is assertion success plus expected incremental leak-check text showing reachable or freed blocks at the annotated points.
