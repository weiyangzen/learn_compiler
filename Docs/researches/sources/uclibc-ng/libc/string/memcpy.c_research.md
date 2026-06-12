# Research: sources/uclibc-ng/libc/string/memcpy.c

## Purpose
implements the portable byte or wide-character `memcpy` fallback

## Important APIs/Data Structures
`Wvoid *Wmemcpy(Wvoid *restrict s1, const Wvoid *restrict s2, size_t n)` maps to `memcpy` or `wmemcpy`; uses `Wchar` pointers and `libc_hidden_def(Wmemcpy)`

## Control Flow
A simple forward loop copies one element at a time until `n` reaches zero, then returns the original destination.

## Dependencies
Depends on `_string.h` for libc type mapping, feature gates, prototypes, and hidden-symbol macros.

## Integration Points
Provides or helps provide the generic libc `memcpy` symbol when no architecture override is selected; visibility is controlled by libc_hidden_def.

## Risks
The implementation is intentionally simple and may be slower than architecture versions. Correctness depends on C-library preconditions: valid ranges, bounded lengths where applicable, and no overlap for memcpy-like APIs.

## Test/Build Signals
Compile under the relevant feature macros (`WANT_WIDE`, `__USE_GNU`, or legacy options as applicable) and run libc string tests for zero length, boundary matches, misses, and alias/visibility expectations.
