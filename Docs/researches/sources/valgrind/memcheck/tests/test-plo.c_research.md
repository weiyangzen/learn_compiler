# Research: sources/valgrind/memcheck/tests/test-plo.c

## Purpose

`test-plo.c` tests Memcheck behavior around partial-loads-ok handling, especially word-sized loads that partially overlap valid memory and loads from freed memory. It uses a hand-written aligned string-length routine that reads eight bytes from a five-byte allocation.

## Important APIs/Data Structures

- `my_ffsll(ULong x)` returns a one-based bit position of the first set bit after scanning a 64-bit word.
- `aligned_strlen(char *s)` assumes an 8-byte-aligned string shorter than eight characters and detects the first NUL byte using little-endian bit tricks.
- `foo(int x)` is a noinline memory-clobber sink used to keep branches observable.
- `main()` allocates aligned memory with `memalign16`, manipulates a small string, then performs a use-after-free word load through `RegWord *words`.
- Types `ULong`, `RegWord`, and helper `memalign16` come from Valgrind test/internal headers.

## Control Flow

`main()` allocates five aligned bytes, writes `"abcd\0"`, and calls `aligned_strlen()`. The eight-byte load partially extends past the allocation; expected Memcheck behavior differs depending on `--partial-loads-ok`. It then replaces the terminator with `'x'`, causing the algorithm to operate on bytes beyond the allocation and potentially propagate undefined data into `my_ffsll()`. After freeing the buffer, it allocates and immediately frees a `RegWord` array, reads `words[1]`, and compares the resulting value to a constant; this should report an address error but should not additionally report an undefined-value error from the comparison.

## Dependencies

The file includes `tests/malloc.h` for aligned allocation, `pub_core_basics.h` for Valgrind core integer types, plus `<stdio.h>` and `<assert.h>`. It assumes 64-bit `ULong`, 8-byte alignment, and little-endian interpretation for `aligned_strlen()`.

## Integration Points

This source is tied to Memcheck configurations that vary `--partial-loads-ok=yes/no`, with comments indicating expected address versus value errors. It also checks Valgrind's model for values loaded from invalid addresses after a freed-memory read.

## Risks

The byte-detection algorithm is architecture-specific and asserts 64-bit width and alignment. The partially out-of-bounds load is intentional undefined behavior in C, so compiler transformations must not erase it; `noinline` annotations and the asm memory clobber help maintain the test shape. Test expectations can differ on non-little-endian or unusual word-size platforms.

## Test/Build Signals

The binary should build in the Valgrind test environment where `memalign16` and `RegWord` are available. Under `--partial-loads-ok=no`, the aligned string loads should be reported as address errors. Under `--partial-loads-ok=yes`, the terminated case should pass while the unterminated case can produce a value error. The freed `words[1]` load should always be an address error, with no follow-on value error from the comparison.
