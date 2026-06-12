# Research: sources/valgrind/none/tests/ppc32/data-cache-instructions.c

## Purpose

`data-cache-instructions.c` tests PowerPC `dcbzl` data-cache block zeroing behavior under Valgrind. It discovers the effective block size, then verifies aligned and unaligned addresses zero the expected cache block.

## Important APIs and Data Structures

- `_POSIX_C_SOURCE 200112L` enables `posix_memalign`.
- `query_block_size()` allocates aligned memory, fills it with `0xff`, executes `dcbzl`, counts zeroed bytes, and requires a size of 16, 32, 64, or 128.
- `test_dcbzl_at(char *addr, char *buffer, int block_size)` verifies only the middle block of a three-block buffer is zeroed.
- `test_dcbzl()` allocates the test buffer and runs aligned, `+1`, and `-1` address cases.

## Control Flow

`main` calls `test_dcbzl`. The test queries the block size using a maximum-size aligned buffer, allocates a three-block buffer aligned to the discovered size, runs three address cases, prints a pass line after each, frees memory, and returns the status.

## Dependencies

The test depends on POSIX aligned allocation, libc memory routines, `assert`, and ppc32 assembler support for `dcbzl`. It assumes Valgrind or hardware exposes one of the known block sizes.

## Integration Points

This test is listed in the ppc32 `Makefile.am` `check_PROGRAMS` and has matching stdout/stderr expected files. It is linked to Valgrind's PowerPC data-cache instruction support and the core logic that determines `dcbz`/`dcbzl` zeroing size.

## Risks

The test intentionally executes an instruction with memory side effects, so incorrect block alignment or size detection produces assert failures. `char` signedness is safe for zero checks but `0xff` comparisons rely on the stored byte value comparing as expected on the target. Unsupported `dcbzl` assembly or unexpected block sizes will fail before useful Valgrind coverage.

## Test and Build Signals

Expected stdout contains three `Passed dcbzl test...` lines for aligned, `1 modulo block_size`, and `block_size - 1 modulo block_size` addresses; expected stderr is empty. Assertion failures identify wrong zeroing range or unsupported block-size behavior.
