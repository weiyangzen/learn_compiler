# Research: sources/valgrind/memcheck/tests/realloc_size_zero_again.c

## Purpose

`realloc_size_zero_again.c` stress-tests repeated transitions through zero-size `realloc` results. It covers the allocator state changes that occur when a block is shrunk to zero and then reused as the input to later `realloc` calls.

## Important APIs and Data Structures

The source uses one `char *p`, nested loop indices `i` and `j`, `malloc`, `realloc`, and `free`. The requested size is `i * j * 512`, which intentionally produces multiple zero-size requests.

## Control Flow

`main` allocates 1024 bytes, then loops `i` from 3 down to 0 and `j` from 0 through 3. Each iteration calls `realloc(p, computed_size)` and assigns the returned pointer back to `p`. After all transitions it calls `free(p)`.

## Dependencies

It depends on `stdlib`. The observable behavior depends on the allocator's and Memcheck replacement allocator's treatment of zero-size realloc.

## Integration Points

This test integrates with Memcheck heap bookkeeping for repeated `realloc` calls where the previous call may have freed the old allocation or returned a special zero-size block.

## Risks

On allocators where `realloc(p, 0)` returns null, later positive-size `realloc(NULL, n)` behaves like `malloc`; on others, the zero-size pointer remains freeable. The test is sensitive to those semantics.

## Test and Build Signals

Expected behavior is successful completion without invalid free, double free, or heap metadata errors across the zero and nonzero resize sequence.
