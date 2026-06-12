# Research: sources/valgrind/massif/tests/malloc_usable.c

## Purpose
This fixture tests Massif's replacement `malloc_usable_size` behavior for valid, null, and bogus pointers.

## Important APIs and Data Structures
- Includes `tests/malloc.h`, `<assert.h>`, `<stdlib.h>`, and `<stdio.h>`.
- Uses `malloc_usable_size`.

## Control Flow
- On non-Darwin and non-Solaris platforms, `main` allocates 99 bytes.
- It asserts the usable size is either 104 or 112 bytes, reflecting allocator rounding.
- It asserts `malloc_usable_size(NULL)` and `malloc_usable_size((void*)0xdeadbeef)` return zero.

## Dependencies
- Depends on platform availability and semantics of `malloc_usable_size` through the test abstraction.
- The test is skipped at compile-time on Darwin and Solaris.

## Integration Points
- Exercises Massif's `ms_malloc_usable_size`, which looks up `HP_Chunk` metadata and returns requested plus slop bytes.

## Risks
- Allocator alignment changes can alter rounded sizes and require expected assertion updates.
- Bogus pointer handling must remain non-crashing and return zero.

## Test/Build Signals
- Passing execution exits without assertion failure.
