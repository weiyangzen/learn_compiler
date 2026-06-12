# Research: sources/uclibc-ng/libc/string/mempcpy.c

## Purpose
implements GNU `mempcpy` or `wmempcpy`, returning the end of the copied destination range

## Important APIs/Data Structures
`Wvoid *Wmempcpy(Wvoid *restrict s1, const Wvoid *restrict s2, size_t n)`; enabled under `__USE_GNU`; hidden weak export

## Control Flow
A forward element loop copies until `n` is zero, then returns the incremented destination pointer rather than the original destination.

## Dependencies
Depends on `_string.h` for libc type mapping, feature gates, prototypes, and hidden-symbol macros.

## Integration Points
Provides or helps provide the generic libc `mempcpy` symbol when no architecture override is selected; visibility is controlled by libc_hidden_weak.

## Risks
The implementation is intentionally simple and may be slower than architecture versions. Correctness depends on C-library preconditions: valid ranges, bounded lengths where applicable, and no overlap for memcpy-like APIs.

## Test/Build Signals
Compile under the relevant feature macros (`WANT_WIDE`, `__USE_GNU`, or legacy options as applicable) and run libc string tests for zero length, boundary matches, misses, and alias/visibility expectations.
