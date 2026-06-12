# Research: sources/newlib-cygwin/newlib/libc/stdlib/arc4random_uniform.c

## Purpose
`arc4random_uniform.c` returns unbiased random integers in `[0, upper_bound)` using rejection sampling.

## Important APIs/Data Structures
`arc4random_uniform(uint32_t upper_bound)` is the exported API and depends on `arc4random()` for raw 32-bit samples.

## Control Flow
The function returns zero for bounds below two, computes `min = -upper_bound % upper_bound`, repeatedly samples `arc4random()` until the value is at least `min`, then returns `r % upper_bound`.

## Dependencies
It depends on `sys/types.h`, `stdlib.h`, `uint32_t`, and `arc4random`.

## Integration Points
It is the bounded-value companion to `arc4random`, avoiding modulo bias for callers that need a uniform range.

## Risks
The loop is theoretically unbounded but has high success probability. Correct unsigned arithmetic in `-upper_bound % upper_bound` is essential. Bounds 0 and 1 intentionally collapse to 0.

## Test/Build Signals
Tests should cover bounds 0, 1, powers of two, non-powers of two, and distribution sanity for rejection paths.
