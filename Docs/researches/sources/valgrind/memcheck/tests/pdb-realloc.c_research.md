# Research: sources/valgrind/memcheck/tests/pdb-realloc.c

## Purpose

`pdb-realloc.c` is a regression test for copying partially defined byte metadata during `realloc`. It targets a historical compressed V-bit bug where copying `VA_BITS2_OTHER` failed to copy the corresponding secondary V-bit table entry.

## Important APIs and Data Structures

The file uses a single heap buffer `char *x`, integer accumulator `t`, and libc `malloc`/`realloc`. The important data state is a 1000-byte block whose bytes are made partially defined by applying `x[i] &= (i & 0xff)` before any explicit initialization.

## Control Flow

`main` allocates 1000 bytes, writes partial definedness into each byte, reallocates the block to 10000 bytes, then reads the first 1000 bytes into `t`. A volatile empty inline assembly keeps the accumulator live.

## Dependencies

It depends only on `stdlib` plus compiler support for GNU-style inline assembly. The metadata behavior is supplied by Memcheck's heap and V-bit implementation.

## Integration Points

This is tied to Memcheck internals such as `copy_address_range_state`, secondary V-bit lookup, and compressed V-bit representation for partially defined bytes.

## Risks

The program intentionally reads partly undefined bytes. Initializing `x` before the `&=` loop or removing the post-realloc read would stop exercising the old failure path.

## Test and Build Signals

The key signal is that the test completes without a Memcheck internal assertion such as a missing secondary V-bit node. Normal undefined-value reports may be expected depending on harness options.
