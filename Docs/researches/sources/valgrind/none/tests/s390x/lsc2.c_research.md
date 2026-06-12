# Research: sources/valgrind/none/tests/s390x/lsc2.c

## Purpose
`lsc2.c` is a broad z13 load/store-on-condition facility 2 regression test, covering load-and-zero-rightmost-byte, load/store high-on-condition, immediate conditional loads, and load-count-to-block-boundary.

## Important APIs/Data Structures
The file uses many macro-generated `test_<instruction>` functions. Core macros include `SMART_RETURN_R64`, `test_range`, `test_each`, `declare_load_high_on_condition`, `declare_store_high_on_condition`, immediate conditional-load generators, and `declare_load_count_to_block_boundary`.

## Control Flow
Individual test functions compute expected values in C, execute one instruction with inline assembly, and compare. `test_short_all` runs bounded ranges, while `test_long_all` can iterate full 32-bit or 64-bit domains. `main` selects long mode only when invoked with `--long`.

## Dependencies
It depends on GNU C, standard integer/bool/string/math/assert headers, and s390x z13 instructions such as `lzrf`, `lzrg`, `llzrgf`, `locfh*`, `stocfh*`, `lochi*`, `lochhi*`, `locghi*`, and `lcbb`.

## Integration Points
This is a high-coverage standalone test in the Valgrind none-tool suite. Its colored pass/fail output can be disabled with `S390_TESTS_NOCOLOR`.

## Risks
The long mode is extremely expensive because the iteration macros can traverse entire integer domains. Pointer construction for `lcbb` uses artificial addresses only for address arithmetic semantics, so changes to constraints can accidentally dereference unsafe memory.

## Test/Build Signals
Normal successful output shows `Tests started:`, many `PASSED` lines, and `Tests ended.`. Failures include `[ERROR]` blocks with actual and expected values.
