# Research: sources/valgrind/memcheck/tests/partial_load.c

## Purpose

`partial_load.c` tests Memcheck handling of invalid loads that are partially inside allocated blocks. It distinguishes word-sized aligned partial loads that `--partial-loads-ok=yes` may suppress from misaligned, non-word-sized, and fully invalid loads that should still be reported.

## Important APIs and Data Structures

The test uses a `long w`, `char *p`, and repeated `calloc`/`free` pairs. It casts undersized allocations to `long *` or `short *` to force invalid reads. A `powerpc64` stderr marker selects architecture-specific expectations.

## Control Flow

`main` asserts pointer and long sizes match, performs a word-sized load from a block one byte too small, then a misaligned word load, then a short load from an undersized block, then a use-after-free word load. It shifts `w` in a loop so the compiler cannot trivially remove the loads.

## Dependencies

It depends on `stdio`, `stdlib`, and `assert`. The behavior is interpreted by Memcheck options rather than Valgrind client requests.

## Integration Points

This file integrates with Memcheck addressability checks and the `--partial-loads-ok` option. It also has architecture-specific expected output because ppc64 can suppress one misaligned partial case differently.

## Risks

Strict-aliasing, alignment traps, or compiler optimization could change whether the invalid loads execute as intended. The assertion `sizeof(long) == sizeof(void*)` narrows supported targets.

## Test and Build Signals

Expected signals are a reduced diagnostic count when partial loads are allowed, retained errors for non-suppressible cases, and no crash from the deliberate invalid accesses when running under Memcheck.
