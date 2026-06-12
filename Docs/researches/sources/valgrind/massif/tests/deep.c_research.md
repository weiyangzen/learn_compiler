# Research: sources/valgrind/massif/tests/deep.c

## Purpose
This fixture builds a long call chain to test Massif stack depth limits, allocator-function filtering, empty filtered traces, and below-main handling.

## Important APIs and Data Structures
- Uses `malloc`.
- Defines a 12-function chain `a1` through `a12`.

## Control Flow
- `main` calls `a1(400)` ten times.
- Each call descends through all 12 functions before allocating.
- Associated test variants use different `--depth` and `--alloc-fn` settings.

## Dependencies
- Depends only on libc allocation.
- Expected behavior relies on no unexpected inlining of the call chain.

## Integration Points
- Exercises `filter_IPs`, `make_ec`, and XTree context creation for traces longer than the requested depth.

## Risks
- Compiler optimization could inline or tail-call functions and alter stack traces.
- Filtering all named functions can produce an empty or near-empty trace; Massif must handle that without corrupting accounting.

## Test/Build Signals
- Passing variants show truncated traces, filtered allocator frames, empty-trace behavior, and below-main output matching expected files.
