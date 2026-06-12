# Research: sources/yasm/libyasm/mergesort.c

## Purpose

`mergesort.c` provides `yasm__mergesort()`, using the platform `mergesort()` when present or a bundled Berkeley stable merge sort fallback otherwise.

## Important APIs/Data Structures

The public API mirrors `qsort`: `yasm__mergesort(void *base, size_t nmemb, size_t size, int (*cmp)(...))`. Fallback internals use `setup()`, `insertionsort()`, pointer-overlay run lists via `EVAL()`, optimized integer/byte copy macros, and natural-run detection.

## Control Flow

The wrapper delegates to libc when `HAVE_MERGESORT` is defined. Otherwise it validates element size, initializes sorted runs into an auxiliary buffer, repeatedly merges run pairs while swapping source and destination buffers, copies back if needed, frees temporary storage, and returns 0 or -1.

## Dependencies

The file depends on `util.h`, `errno.h`, and `string.h`; fallback allocation uses `yasm_xmalloc()`/`yasm_xfree()`.

## Integration Points

Any libyasm code needing a stable sort can call this wrapper and avoid platform-specific availability checks.

## Risks

The fallback requires element sizes large enough to overlay pointer links (`size >= PSIZE / 2`) and relies on low-level pointer arithmetic/alignment assumptions. Comparator correctness is critical because natural-run detection and exponential merge search reuse comparison sense heavily.

## Test and Build Signals

Signals are successful builds on systems with and without native `mergesort()`, sorting randomized and already sorted arrays, preserving stability for equal keys, and returning `EINVAL`/`-1` for unsupported element sizes in the fallback path.
