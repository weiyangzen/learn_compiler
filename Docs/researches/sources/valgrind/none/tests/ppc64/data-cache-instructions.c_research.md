# Research: sources/valgrind/none/tests/ppc64/data-cache-instructions.c

## Purpose

`data-cache-instructions.c` tests Valgrind's ppc64 handling of the `dcbzl` data-cache block zero instruction. It discovers the effective zeroing block size, then verifies that `dcbzl` zeros exactly the expected cache block for aligned and deliberately unaligned addresses inside a controlled buffer.

## Important APIs and Data Structures

- `MAX_DCBZL_SZB` is the largest known `dcbzl` effect size used to size the probing allocation.
- `query_block_size()` allocates an aligned test region, fills it with `0xff`, executes `dcbzl 0, rb`, counts zeroed bytes, asserts the block size is one of 16, 32, 64, or 128, and returns the size.
- `test_dcbzl_at(char *addr, char *buffer, int block_size)` resets a three-block buffer, executes `dcbzl` at `addr`, and asserts that only the middle block was zeroed.
- `test_dcbzl()` orchestrates size discovery, aligned allocation, three address-position checks, and status reporting.
- `main()` returns the status from `test_dcbzl()`.

## Control Flow

The program first calls `query_block_size()` to infer the actual zeroing width by counting bytes changed by a single `dcbzl`. It then allocates a buffer of three such blocks aligned to that block size. Three calls to `test_dcbzl_at()` exercise the middle region: once at the aligned block start, once at one byte after the block start, and once at one byte before the next block boundary. Each call verifies the first and third blocks remain `0xff` and the middle block becomes zero.

## Dependencies

The test uses `_POSIX_C_SOURCE 200112L` for `posix_memalign()`, standard allocation and string APIs, `assert()`, and inline ppc64 assembly. It binds a C variable to register `r14` in the discovery path and uses inline assembly operands for `dcbzl`. Correct behavior depends on executing on a processor or emulator where `dcbzl` exists and has one of the asserted block sizes.

## Integration Points

`Makefile.am` builds `data-cache-instructions` as a ppc64 check program and distributes its expected outputs and test descriptor. The file also documents that it derives from earlier `dcbzl` support testing and from Valgrind machine-code logic that needs to know PowerPC `dcbz`/`dcbzl` behavior. It directly targets Valgrind's instruction emulation rather than application-level cache behavior.

## Risks

The test is intentionally hardware-sensitive: an unexpected `dcbzl` block size trips an assertion even if the instruction otherwise works. Misaligned address behavior must match the architectural block-selection semantics or the middle-block assertions fail. `char` signedness is safe for zero comparisons but can make `0xff` byte values appear negative; the assertions compare against the same assigned byte pattern. Allocation failure returns an error code and prints a diagnostic rather than continuing.

## Test/Build Signals

Build signals include successful compilation with ppc64 inline assembly and availability of `posix_memalign()`. Runtime success prints three `Passed dcbzl test...` lines and exits zero. A failed assertion indicates either Valgrind instruction emulation, block-size discovery, alignment assumptions, or host instruction support is wrong for this test.
