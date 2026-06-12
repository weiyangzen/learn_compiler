# Research: sources/valgrind/dhat/tests/basic.c

## Purpose

`basic.c` is a compact heap-mode regression for ordinary allocation, calloc zeroing, realloc accounting, explicit frees, read/write byte totals, and ignored ad-hoc client requests outside ad-hoc mode.

## Important APIs/data structures

The test uses `malloc`, `calloc`, `realloc`, `free`, indexed `int64_t` and `char` accesses, and `DHAT_AD_HOC_EVENT` from `dhat/dhat.h`.

## Control flow

`main()` allocates 1000 bytes as `int64_t*`, performs one 8-byte write and one 8-byte read/write pair. It allocates 2000 zeroed bytes and copies the first half into the second half, producing 1000 bytes read and 1000 bytes written. It reallocates the first allocation to 3000 bytes, which DHAT treats as a copy of the old 1000 bytes, then writes 500 bytes in the expanded area. It shrinks the calloc block to 1000 bytes, again treated as a 1000-byte implicit copy for accounting. After freeing `c`, the comments summarize the intended totals: 3008 bytes read and 3516 bytes written. Finally it emits an ad-hoc event that should be ignored in heap mode.

## Dependencies

The file depends on DHAT heap-mode memory instrumentation and `realloc` accounting in `dh_main.c`. It includes `dhat.h` only to check mode filtering of ad-hoc requests.

## Integration points

`basic` is built through `Makefile.am` with `-Wno-uninitialized`, likely because the intentional read from `m[1]` may be uninitialized from the compiler's perspective. It is paired with `basic.vgtest` and `basic.stderr.exp`.

## Risks

Compiler optimizations or changed realloc semantics in DHAT can shift expected read/write totals. The uninitialized read is intentional for access accounting, not value correctness, so warning flags must remain aligned with the test's design.

## Test/build signals

Expected signals are stable total read/write bytes, correct handling of shrink and growth realloc as allocation-like events, no ad-hoc event contribution in heap mode, and clean filtered stderr comparison.
