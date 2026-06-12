# Research: sources/valgrind/memcheck/tests/amd64/filter_malloc_zone

## Purpose
This filter normalizes Darwin allocator naming by converting `malloc_zone_memalign` to `posix_memalign`.

## Important APIs/Data Structures
The script pipes `./filter_stderr "$@"` into `sed 's/malloc_zone_memalign/posix_memalign/'`.

## Control Flow
It applies the standard local stderr filter first, then performs one allocator-name substitution.

## Dependencies
It depends on `/bin/sh`, local `filter_stderr`, and `sed`.

## Integration Points
Used by amd64 tests whose expected output should be allocator-name stable across Darwin and non-Darwin platforms.

## Risks
Only the first occurrence per line is replaced because the `sed` command lacks `g`; this is acceptable only if one occurrence is expected.

## Test/Build Signals
Filtered stderr should use `posix_memalign` in expected comparisons even when Darwin emits `malloc_zone_memalign`.
