# Research: sources/rust/compiler/rustc_public_bridge/src/alloc.rs

## Purpose

`alloc.rs` implements rustc-side allocation helpers used to create, encode, fetch, and filter MIR interpreter allocations for stable public consumption.

## Important APIs and Data Structures

- `create_ty_and_layout` queries the layout for a rustc type in a fully monomorphized typing environment.
- `try_new_scalar` writes a scalar into a fresh rustc `Allocation`.
- `try_new_slice` creates a fat-pointer allocation from an allocation ID and metadata value.
- `try_new_indirect` fetches a global memory allocation by `AllocId`.
- `allocation_filter` extracts bytes, initialization state, provenance pointers, alignment, and mutability for a given `AllocRange` into `B::Allocation`.

## Control Flow

Scalar and slice constructors allocate uninitialized memory of the requested layout size/alignment, write scalar values into precise ranges, and translate write failures through the bridge error type. `allocation_filter` reads bytes for the requested range, marks uninitialized bytes as `None`, filters provenance entries to the range, adjusts offsets to be range-relative, and delegates stable allocation construction to the bridge trait.

## Dependencies

The file depends on `rustc_abi`, `rustc_middle::mir::interpret`, rustc layout APIs, `CompilerCtxt`, bridge `Tables`, bridge `Allocation`, and bridge `Error`.

## Integration Points

Stable MIR/type constant conversion uses these helpers when materializing allocated constants and memory-backed global allocations. `CompilerCtxt` provides typing environment and allocation range abstractions.

## Risks

Allocation extraction is range-sensitive and must preserve provenance offsets correctly. Slice construction assumes pointer-size layout and metadata placement. `try_new_indirect` unwraps a global allocation as memory, so non-memory allocation IDs would panic.

## Test and Build Signals

Signals include layout queries for monomorphic types, scalar writes for integer and pointer scalars, slice/fat-pointer constants, uninitialized byte handling, provenance preservation, range filtering, and error conversion on invalid writes.
