# Research: sources/valgrind/massif/tests/ignored.c

## Purpose
This fixture tests `--ignore-fn` behavior for malloc, free, and realloc, including reallocating blocks whose original allocation was ignored.

## Important APIs and Data Structures
- Uses `malloc`, `realloc`, and `free`.
- `ignore1` allocates and frees within an ignored function.
- `ignore2` reallocates both ignored and non-ignored blocks from an ignored function.

## Control Flow
- `main` allocates one normal block and gets one ignored block from `ignore1`.
- It reallocates the normal block outside ignored functions, then reallocates the ignored block outside ignored functions.
- It calls `ignore2` to perform reallocations under an ignored stack frame.
- It finally calls `realloc(ignored_x, 0)` to exercise the free-equivalent path.

## Dependencies
- Depends only on libc allocation.
- The expected behavior depends on the associated `.vgtest` selecting one or more ignored function names.

## Integration Points
- Directly targets Massif's ignored-allocation handling in `filter_IPs`, `record_block`, `unrecord_block`, and `realloc_block`.

## Risks
- The pointer `x` is passed by value into `ignore2`, so reallocated results there are intentionally local; changing that would alter memory lifetime.
- Ignored realloc semantics are subtle because Massif must avoid subtracting bytes that were never counted.

## Test/Build Signals
- Passing output shows normal allocations counted, ignored allocations omitted, and no negative heap totals during realloc/free paths.
