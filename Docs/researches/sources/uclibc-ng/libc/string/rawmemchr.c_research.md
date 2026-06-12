# Research: sources/uclibc-ng/libc/string/rawmemchr.c

## Purpose
implements GNU `rawmemchr`, an unbounded search for a byte known to exist

## Important APIs/Data Structures
`void *rawmemchr(const void *s, int c)`; byte pointer scanner; `libc_hidden_def(rawmemchr)`

## Control Flow
The loop advances until `*r == (unsigned char)c` and returns the matching address. It does not take a length.

## Dependencies
Depends on `_string.h` for libc type mapping, feature gates, prototypes, and hidden-symbol macros.

## Integration Points
Provides or helps provide the generic libc `rawmemchr` symbol when no architecture override is selected; visibility is controlled by libc_hidden_def.

## Risks
The implementation is intentionally simple and may be slower than architecture versions. Correctness depends on C-library preconditions: valid ranges, bounded lengths where applicable, and no overlap for memcpy-like APIs.

## Test/Build Signals
Compile under the relevant feature macros (`WANT_WIDE`, `__USE_GNU`, or legacy options as applicable) and run libc string tests for zero length, boundary matches, misses, and alias/visibility expectations.
