# Research: sources/llvm-project/polly/lib/External/isl/isl_sort.c

## Purpose
This file provides `isl_sort`, a generic stable merge-sort wrapper with a comparator that accepts user data. It avoids relying on platform-specific `qsort_r` signatures.

## Important APIs and Data Structures
The public API is `isl_sort(void *pbase, size_t total_elems, size_t size, cmp, arg)`. Internally, `MergeSort` allocates one temporary buffer and `msort` recursively sorts and merges byte ranges using `memcpy`. The comparator signature is `int (*cmp)(const void *, const void *, void *)`.

## Control Flow
`isl_sort` delegates to `MergeSort`. If there are fewer than two elements, sorting returns immediately. Otherwise, a temporary buffer of `nmemb * size` is allocated, `msort` recursively sorts the upper and lower halves, then merges only ranges that need reordering and copies the changed block back.

## Dependencies
It includes standard `errno.h`, `string.h`, and `stdlib.h`, plus `isl_sort.h`. Allocation failure sets `errno = ENOMEM`.

## Integration Points
Internal code uses this when it needs deterministic sorting with an extra comparator argument, such as sorting SCC successor indices in `isl_scheduler_scc.c`.

## Risks
The allocation size is `nmemb * size` without an explicit overflow check. Comparator correctness is critical; unstable or inconsistent comparators can produce undefined ordering. The implementation manipulates raw byte pointers, so element size must match the caller's array layout.

## Test/Build Signals
Build success is simple C compilation. Behavioral signals include callers that depend on sorted integer lists or deterministic ordering of internal arrays; memory-checking tests should cover allocation and boundary cases.
