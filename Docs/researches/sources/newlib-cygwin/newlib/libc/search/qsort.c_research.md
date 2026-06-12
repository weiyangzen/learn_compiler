# Research: sources/newlib-cygwin/newlib/libc/search/qsort.c

## Purpose
Implements in-place quicksort for `qsort` and, through preprocessor inclusion, the BSD and GNU `qsort_r` variants.

## Important APIs/Data Structures
`qsort`, `__bsd_qsort_r` or `qsort_r` depending on macros, `cmp_t`, `med3`, `swapfunc`, `SWAPINIT`, `CMP`, and `PARAMETER_STACK_LEVELS`.

## Control Flow
The algorithm insertion-sorts tiny partitions, chooses pivots with median-of-three/ninther logic, partitions equal keys at both ends, swaps equal runs back into place, and uses a small explicit parameter stack to reduce recursive stack use before falling back to recursion when needed.

## Dependencies
`_ansi.h`, `sys/cdefs.h`, `stdlib.h`, comparator callbacks, and compile-time mode macros from wrapper files.

## Integration Points
Provides libc sorting APIs and is included by the qsort_r wrapper translation units.

## Risks
Comparator side effects or inconsistent ordering can produce undefined user-visible order. Shared source means small macro mistakes affect three ABI variants. Swap logic assumes object size and alignment tests are correct.

## Test/Build Signals
Build signals include compiling all three variants where enabled. Tests should include empty arrays, single elements, duplicate-heavy arrays, unaligned element sizes, large arrays, and thunk-sensitive qsort_r comparators.
