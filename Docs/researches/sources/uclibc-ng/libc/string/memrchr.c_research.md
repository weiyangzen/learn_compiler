# Research: sources/uclibc-ng/libc/string/memrchr.c

## Purpose
implements GNU reverse byte search `memrchr`

## Important APIs/Data Structures
`void *memrchr(const void *s, int c, size_t n)`; reverse pointer initialized to `s + n`; `libc_hidden_def(memrchr)`

## Control Flow
The loop pre-decrements the pointer, compares against `c` as unsigned byte, and returns the first reverse match or `NULL`.

## Dependencies
Depends on `_string.h` for libc type mapping, feature gates, prototypes, and hidden-symbol macros.

## Integration Points
Provides or helps provide the generic libc `memrchr` symbol when no architecture override is selected; visibility is controlled by libc_hidden_def.

## Risks
The implementation is intentionally simple and may be slower than architecture versions. Correctness depends on C-library preconditions: valid ranges, bounded lengths where applicable, and no overlap for memcpy-like APIs.

## Test/Build Signals
Compile under the relevant feature macros (`WANT_WIDE`, `__USE_GNU`, or legacy options as applicable) and run libc string tests for zero length, boundary matches, misses, and alias/visibility expectations.
