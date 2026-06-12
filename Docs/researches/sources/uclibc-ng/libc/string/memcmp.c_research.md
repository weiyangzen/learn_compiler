# Research: sources/uclibc-ng/libc/string/memcmp.c

## Purpose
implements `memcmp` and the wide `wmemcmp` variant through shared type macros

## Important APIs/Data Structures
`int Wmemcmp(const Wvoid *s1, const Wvoid *s2, size_t n)`; `Wuchar` pointers; optional `strong_alias(memcmp,bcmp)` under legacy config

## Control Flow
The byte variant subtracts the first differing unsigned byte and returns that difference. The wide variant scans equal elements and returns -1, 0, or 1 based on ordering.

## Dependencies
Depends on `_string.h` for libc type mapping, feature gates, prototypes, and hidden-symbol macros.

## Integration Points
Provides or helps provide the generic libc `memcmp` symbol when no architecture override is selected; visibility is controlled by libc_hidden_def, strong_alias.

## Risks
The implementation is intentionally simple and may be slower than architecture versions. Correctness depends on C-library preconditions: valid ranges, bounded lengths where applicable, and no overlap for memcpy-like APIs.

## Test/Build Signals
Compile under the relevant feature macros (`WANT_WIDE`, `__USE_GNU`, or legacy options as applicable) and run libc string tests for zero length, boundary matches, misses, and alias/visibility expectations.
