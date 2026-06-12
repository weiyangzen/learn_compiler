# Research: sources/uclibc-ng/libc/misc/dirent/alphasort64.c

## Purpose

`alphasort64.c` supplies the large-file `alphasort64` comparator on non-64-bit word-size builds. On native 64-bit builds it compiles no body because `alphasort.c` aliases the regular comparator to the 64-bit name.

## Important APIs/Data Structures

- Public API when `__WORDSIZE != 64`: `int alphasort64(const struct dirent64 **a, const struct dirent64 **b)`.
- Uses `strcoll` over `d_name`.
- Gated by `<_lfs_64.h>` and `__WORDSIZE`.

## Control Flow

For non-64-bit builds the function compares two `struct dirent64` names and returns the `strcoll` result. For 64-bit builds, preprocessing excludes the function body.

## Dependencies

It depends on LFS configuration, `<dirent.h>`, `<string.h>`, `and dirstream.h` only when a body is emitted.

## Integration Points

It integrates the dirent large-file ABI with `scandir64` and callers that request `alphasort64`.

## Risks

The main risk is build-configuration asymmetry: 64-bit builds rely on the alias in `alphasort.c`, while non-64-bit builds rely on this file's real function.

## Test/Build Signals

Build with `__WORDSIZE != 64` should expose `alphasort64`; 64-bit builds should avoid duplicate symbols. Functional checks mirror `alphasort` with `struct dirent64` inputs.
