# Research: sources/uclibc-ng/libc/string/memmem.c

## Purpose
implements GNU `memmem` substring search when `__USE_GNU` is enabled

## Important APIs/Data Structures
`void *memmem(const void *haystack`, `size_t haystacklen`, `const void *needle`, `size_t needlelen); local pointers ph`, `pn`, `plast; inner index n`

## Control Flow
An empty needle returns `haystack`. Otherwise the function slides `ph` through the last viable start position and compares bytes in an inner loop until the full needle matches or all starts are exhausted.

## Dependencies
Depends on `_string.h` for libc type mapping, feature gates, prototypes, and hidden-symbol macros.

## Integration Points
Provides or helps provide the generic libc `memmem` symbol when no architecture override is selected; visibility is controlled by no explicit hidden/alias macro in this file.

## Risks
The implementation is intentionally simple and may be slower than architecture versions. Correctness depends on C-library preconditions: valid ranges, bounded lengths where applicable, and no overlap for memcpy-like APIs.

## Test/Build Signals
Compile under the relevant feature macros (`WANT_WIDE`, `__USE_GNU`, or legacy options as applicable) and run libc string tests for zero length, boundary matches, misses, and alias/visibility expectations.
