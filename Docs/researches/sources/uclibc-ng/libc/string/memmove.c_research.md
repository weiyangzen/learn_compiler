# Research: sources/uclibc-ng/libc/string/memmove.c

## Purpose
implements the portable byte or wide-character overlap-safe `memmove` fallback

## Important APIs/Data Structures
`Wvoid *Wmemmove(Wvoid *s1, const Wvoid *s2, size_t n)` maps to `memmove` or `wmemmove`; uses source and destination `Wchar` pointers

## Control Flow
If source is at or after destination, it copies forward. Otherwise it indexes from the end and copies backward to preserve overlapping source bytes.

## Dependencies
Depends on `_string.h` for libc type mapping, feature gates, prototypes, and hidden-symbol macros.

## Integration Points
Provides or helps provide the generic libc `memmove` symbol when no architecture override is selected; visibility is controlled by libc_hidden_def.

## Risks
The implementation is intentionally simple and may be slower than architecture versions. Correctness depends on C-library preconditions: valid ranges, bounded lengths where applicable, and no overlap for memcpy-like APIs.

## Test/Build Signals
Compile under the relevant feature macros (`WANT_WIDE`, `__USE_GNU`, or legacy options as applicable) and run libc string tests for zero length, boundary matches, misses, and alias/visibility expectations.
