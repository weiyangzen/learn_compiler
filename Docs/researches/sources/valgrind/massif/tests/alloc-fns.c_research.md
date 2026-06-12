# Research: sources/valgrind/massif/tests/alloc-fns.c

## Purpose
This C fixture creates several shallow allocation call chains to test Massif's `--alloc-fn` filtering and aggregation of allocation contexts.

## Important APIs and Data Structures
- Uses `malloc` from `<stdlib.h>`.
- Function chains `a1` through `a4`, `b1` through `b4`, `c1` through `c4`, and `d1` through `d4` provide named stack frames.

## Control Flow
- `main` performs repeated 400-byte allocations through the call chains.
- Some calls enter at deeper chain levels (`d2`, `d3`, `d4`) so expected output can distinguish filtered and unfiltered stack prefixes.
- Allocations are intentionally leaked to keep them live in Massif snapshots.

## Dependencies
- Depends only on libc allocation.
- The regression harness supplies Massif options through paired `.vgtest` files.

## Integration Points
- Exercises Massif's `alloc_fns` list and `filter_IPs` stack trimming.
- Expected output validates that custom allocator-frame names do not appear as meaningful attribution nodes.

## Risks
- Compiler inlining could collapse the intended stack frames; the simple functions rely on default test build behavior.
- Non-16-byte allocator slop is avoided by using 400-byte allocations, so changing sizes would affect expected accounting.

## Test/Build Signals
- Successful tests show stable Massif tree entries for the non-filtered caller frames and no unexpected slop bytes.
