# Research: sources/uclibc-ng/libc/string/memchr.c

## Purpose
implements the byte or wide-character `memchr` search primitive through `_string.h` type macros

## Important APIs/Data Structures
`Wvoid *Wmemchr(const Wvoid *s, Wint c, size_t n)` maps to `memchr` or `wmemchr`; uses `Wuchar` scanning and `libc_hidden_def(Wmemchr)`

## Control Flow
The function casts the input to a `Wuchar` pointer, scans forward while `n` remains, returns the matching element address, and returns `NULL` if not found.

## Dependencies
Depends on `_string.h` for libc type mapping, feature gates, prototypes, and hidden-symbol macros.

## Integration Points
Provides or helps provide the generic libc `memchr` symbol when no architecture override is selected; visibility is controlled by libc_hidden_def.

## Risks
The implementation is intentionally simple and may be slower than architecture versions. Correctness depends on C-library preconditions: valid ranges, bounded lengths where applicable, and no overlap for memcpy-like APIs.

## Test/Build Signals
Compile under the relevant feature macros (`WANT_WIDE`, `__USE_GNU`, or legacy options as applicable) and run libc string tests for zero length, boundary matches, misses, and alias/visibility expectations.
