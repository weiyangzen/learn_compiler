# Research: sources/uclibc-ng/libc/string/stpcpy.c

## Purpose
implements `stpcpy` or the wide `wcpcpy` variant

## Important APIs/Data Structures
`Wchar *Wstpcpy(Wchar *restrict s1, const Wchar *restrict s2)`; `_string.h` wide/byte macros; hidden export for byte build

## Control Flow
The function copies through the terminating zero in a compact assignment loop and returns `s1 - 1`, the address of the destination terminator.

## Dependencies
Depends on `_string.h` for libc type mapping, feature gates, prototypes, and hidden-symbol macros.

## Integration Points
Provides or helps provide the generic libc `stpcpy` symbol when no architecture override is selected; visibility is controlled by libc_hidden_def.

## Risks
The implementation is intentionally simple and may be slower than architecture versions. Correctness depends on C-library preconditions: valid ranges, bounded lengths where applicable, and no overlap for memcpy-like APIs.

## Test/Build Signals
Compile under the relevant feature macros (`WANT_WIDE`, `__USE_GNU`, or legacy options as applicable) and run libc string tests for zero length, boundary matches, misses, and alias/visibility expectations.
