# Research: sources/uclibc-ng/libc/string/memccpy.c

## Purpose
implements `memccpy`, copying bytes from `s2` to `s1` until either `n` bytes are copied or byte `c` is copied

## Important APIs/Data Structures
`void *memccpy(void *restrict s1, const void *restrict s2, int c, size_t n)`; byte pointers `r1` and `r2`; `libc_hidden_def(memccpy)`

## Control Flow
A single post-increment loop assigns `*r1++ = *r2++`, compares the copied byte as `unsigned char`, and stops on match or count exhaustion. It returns `NULL` when the loop exhausted `n`, otherwise the byte after the copied match.

## Dependencies
Depends on `_string.h` for libc type mapping, feature gates, prototypes, and hidden-symbol macros.

## Integration Points
Provides or helps provide the generic libc `memccpy` symbol when no architecture override is selected; visibility is controlled by libc_hidden_def.

## Risks
The implementation is intentionally simple and may be slower than architecture versions. Correctness depends on C-library preconditions: valid ranges, bounded lengths where applicable, and no overlap for memcpy-like APIs.

## Test/Build Signals
Compile under the relevant feature macros (`WANT_WIDE`, `__USE_GNU`, or legacy options as applicable) and run libc string tests for zero length, boundary matches, misses, and alias/visibility expectations.
