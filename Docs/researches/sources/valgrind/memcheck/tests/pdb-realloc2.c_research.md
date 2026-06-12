# Research: sources/valgrind/memcheck/tests/pdb-realloc2.c

## Purpose

`pdb-realloc2.c` more systematically checks that `realloc` preserves partially defined byte metadata and marks newly extended bytes undefined. It validates Memcheck's address-range permission and V-bit copying across many sizes.

## Important APIs and Data Structures

The file defines `UChar`, `UInt`, a deterministic `myrand`, `barf`, and `do_test`. It uses `VALGRIND_GET_VBITS` from `memcheck/memcheck.h` to copy V-bit metadata for a heap block into a verifier buffer.

## Control Flow

`do_test` fills a buffer with a repeatable mix of fully defined `0xff`, fully defined `0`, and partially defined bytes. It extends the allocation one byte at a time through 100 `realloc` calls, retrieves V bits for the enlarged block, verifies the original metadata pattern, then verifies the 100 extension bytes are undefined. `main` runs this over small, medium, and larger sizes.

## Dependencies

It depends on `assert`, `stdlib`, `stdio`, and `memcheck/memcheck.h`. The deterministic pseudo-random generator avoids libc RNG differences.

## Integration Points

The test directly integrates with Memcheck's client V-bit API and heap metadata update path for repeated `realloc` growth.

## Risks

Changing the fill probabilities, seed reset, or extension-size assumptions can weaken coverage. The test is specific to Memcheck semantics for undefined bytes returned by `realloc` extension.

## Test and Build Signals

Expected stdout includes `pdb_realloc: z = ...` progress and `pdb-realloc2: done`. Any mismatch calls `barf` with the size and offset, making failures localizable.
