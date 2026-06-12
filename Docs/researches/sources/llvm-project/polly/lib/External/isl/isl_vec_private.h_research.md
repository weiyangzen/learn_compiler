# Research: sources/llvm-project/polly/lib/External/isl/isl_vec_private.h

## Purpose

`isl_vec_private.h` defines the private `isl_vec` representation and declares internal vector helpers used by isl implementation files.

## Important APIs and Data Structures

- `struct isl_vec` contains reference count, context pointer, logical size, element pointer, and backing `isl_blk`.
- Declared helpers include hashing, copy-on-write, least-common-multiple computation, bulk set, zero predicate, expansion, and reordering.
- It includes `isl_blk.h`, public `isl/vec.h`, and `isl_reordering.h`.

## Control Flow

The header has no executable flow. It establishes that `el` points into `block.data`, and implementation code must keep those fields synchronized after allocation or extension.

## Dependencies

The private vector representation depends on `isl_blk` for memory management, `isl_int` through the public vector declarations, and `isl_reordering` for dimension/order transformations.

## Integration Points

This header is consumed by `isl_vec.c` and other internals that need direct vector access for performance. It links vector storage to reordering machinery used by parameter and dimension alignment.

## Risks

Direct access to `el`, `size`, and `block` can bypass copy-on-write and bounds checks. Any change to the backing block representation must update allocation, extension, and free logic in `isl_vec.c` and all private users.

## Test and Build Signals

Build coverage should include all internal users of `isl_vec_private.h`. Runtime signals come from vector allocation, mutation, hashing, expansion, and reordering tests, especially after changes to struct layout or backing allocation.
