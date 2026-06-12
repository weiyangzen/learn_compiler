# Research: sources/valgrind/cachegrind/tests/ann2-basic.rs

## Purpose
This twenty-line source fixture supports Cachegrind `ann2` annotation tests, giving enough line range to cover ordinary annotated lines.

## Important APIs/Data Structures
There are no APIs. The important data is the line sequence from `one` through `twenty`.

## Control Flow
No code is executed. The annotation tool maps costs from `ann2.cgout` onto this source text.

## Dependencies
It is listed in `EXTRA_DIST` with `ann2.cgout` and the other `ann2-*` source fixtures.

## Integration Points
This file is the main positive source fixture for `ann2`, while sibling files cover stale, negative, and past-the-end edge cases.

## Risks
Line layout is the behavioral contract. Any edit can shift output and invalidate `.post.exp`.

## Test/Build Signals
No build signal applies. Passing `ann2` annotation output comparison is the test signal.
