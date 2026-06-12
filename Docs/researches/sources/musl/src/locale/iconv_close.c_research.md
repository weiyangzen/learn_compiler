# Research: sources/musl/src/locale/iconv_close.c

## Purpose

`iconv_close.c` implements the standard `iconv_close()` API for descriptors created by `iconv_open()` in `iconv.c`. Its only runtime job is to free descriptors that were heap-allocated for stateful source encodings.

## Important APIs/Data Structures

- `int iconv_close(iconv_t cd)`: closes an iconv conversion descriptor and returns `0`.
- Descriptor low-bit convention:
  - Odd `iconv_t` values are packed stateless descriptors and are not heap pointers.
  - Even/low-bit-clear `iconv_t` values are pointers to `struct stateful_cd` allocated by `iconv_open()`.

The structure definition lives in `iconv.c`, but `iconv_close.c` does not need to know its fields because it only passes the pointer to `free()`.

## Control Flow

1. Include `<iconv.h>` for `iconv_t`.
2. Include `<stdlib.h>` for `free()`.
3. In `iconv_close()`, cast `cd` to `size_t` and check its low bit.
4. If the low bit is clear, call `free((void *)cd)`.
5. Return `0` unconditionally.

## Dependencies

- Depends directly on the descriptor representation created by `iconv.c`.
- Depends on allocated descriptors being returned with low bit clear, which normal `malloc()` alignment provides.
- Does not inspect source or target encodings and does not reset conversion state before freeing.

## Integration Points

- Paired with `iconv_open()` allocation for `UTF_16`, `UTF_32`, `UCS2`, and `ISO2022_JP` source encodings.
- Stateless descriptors created by `combine_to_from()` in `iconv.c` are encoded odd values and are intentionally ignored by `free()`.
- Public callers use it as the lifecycle endpoint for all `iconv_t` descriptors, regardless of whether any heap allocation was involved.

## Risks

- If `iconv.c` changes the descriptor packing convention, this file must change in lockstep.
- Passing an invalid descriptor can result in freeing an invalid pointer if the low bit is clear; there is no validation layer.
- The unconditional success return means caller misuse is not detectable through this API.
- Portability depends on casting `iconv_t` to `size_t` preserving the low bit.

## Test/Build Signals

- A build verifies the public symbol and required includes.
- Lifecycle tests should open and close both stateless descriptors, such as UTF-8 to UTF-8, and stateful descriptors, such as UTF-8 target from UTF-16 source.
- Memory-checking tests should verify stateful descriptors are freed and stateless packed descriptors are not passed to `free()`.
