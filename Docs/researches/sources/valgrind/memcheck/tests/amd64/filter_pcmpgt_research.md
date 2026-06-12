# Research: sources/valgrind/memcheck/tests/amd64/filter_pcmpgt

## Purpose
This filter normalizes `pcmpgt` test output by applying allocation filtering and harmonizing platform-specific typedef names.

## Important APIs/Data Structures
It runs `../filter_allocs "$@"` and then replaces `unsigned long long` with `unsigned long`.

## Control Flow
The pipeline first removes allocation-address variability, then normalizes Darwin-style `uint64_t` formatting differences.

## Dependencies
It depends on `/bin/sh`, `../filter_allocs`, and `sed`.

## Integration Points
Used by `pcmpgt.vgtest` in the amd64 directory to make stderr stable across platforms.

## Risks
The typedef substitution is broad; unexpected text containing `unsigned long long` would also be rewritten.

## Test/Build Signals
Expected output should not differ solely because a platform renders `uint64_t` as `unsigned long long`.
