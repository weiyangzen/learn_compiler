# Research: sources/uclibc-ng/libc/string/stpncpy.c

## Purpose
implements bounded `stpncpy`/wide variant semantics

## Important APIs/Data Structures
`Wchar *Wstpncpy(Wchar *restrict s1, const Wchar *restrict s2, size_t n)`; destination/source cursors from `_string.h` macros

## Control Flow
The function copies nonzero source elements until `n` expires or a terminator is copied, records the end pointer at the terminator position, then pads the remaining destination with zeros before returning the recorded end.

## Dependencies
Depends on `_string.h` for libc type mapping, feature gates, prototypes, and hidden-symbol macros.

## Integration Points
Provides or helps provide the generic libc `stpncpy` symbol when no architecture override is selected; visibility is controlled by no explicit hidden/alias macro in this file.

## Risks
The implementation is intentionally simple and may be slower than architecture versions. Correctness depends on C-library preconditions: valid ranges, bounded lengths where applicable, and no overlap for memcpy-like APIs.

## Test/Build Signals
Compile under the relevant feature macros (`WANT_WIDE`, `__USE_GNU`, or legacy options as applicable) and run libc string tests for zero length, boundary matches, misses, and alias/visibility expectations.
