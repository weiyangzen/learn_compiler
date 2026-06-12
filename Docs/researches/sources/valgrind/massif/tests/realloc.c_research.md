# Research: sources/valgrind/massif/tests/realloc.c

## Purpose
This fixture tests Massif handling of standard realloc edge cases.

## Important APIs and Data Structures
- Uses `realloc`.
- Tracks pointer `x` and an unused pointer `y` for bogus realloc result storage.

## Control Flow
- `realloc(NULL, 800)` exercises malloc-equivalent behavior.
- `realloc(x, 800)` exercises same-size behavior.
- `realloc(x, 400)` shrinks in place.
- `realloc(x, 1200)` grows and may move.
- `realloc(x + 10, 1600)` exercises bogus realloc handling.
- `realloc(x, 0)` exercises free-equivalent behavior.

## Dependencies
- Depends on libc realloc semantics and Valgrind replacement malloc behavior.
- Makefile suppresses warnings about freeing/reallocating non-heap objects.

## Integration Points
- Directly targets Massif's `realloc_block` control flow, including null, zero, bogus, shrink, and growth cases.

## Risks
- Underlying allocator usable-size behavior determines whether growth moves or stays.
- Bogus realloc must not corrupt Massif's hash table or accounting.

## Test/Build Signals
- Passing output shows correct heap totals across all realloc cases and no crash for the bogus pointer.
