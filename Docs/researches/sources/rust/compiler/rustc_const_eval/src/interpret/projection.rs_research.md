# Research: sources/rust/compiler/rustc_const_eval/src/interpret/projection.rs

## Purpose

`projection.rs` implements shared MIR place projection logic for memory places, places, operands, and immediates. It provides a symmetric `Projectable` abstraction so field, downcast, index, subslice, dereference, and transmute-like projections can be applied consistently across read and write paths.

The file centralizes layout, metadata, bounds, and offset computations while delegating representation-specific offsetting to each `Projectable` implementation.

## Important APIs/Data Structures

- `OffsetMode` distinguishes in-bounds offsetting from wrapping offsetting.
- `Projectable<'tcx, Prov>` requires `layout`, `meta`, `offset_with_meta`, and `to_op`, and provides default `len`, `offset`, and `transmute` helpers.
- `ArrayIterator<'a, 'tcx, Prov, P>` iterates projected array fields without repeatedly recomputing layout and bounds.
- Projection APIs on `InterpCx` include `project_field`, `project_fields`, `project_downcast`, `project_downcast_named`, `project_index`, `project_to_simd`, `project_array_fields`, `project_subslice`, and `project`.

## Control Flow

`Projectable::len` reads dynamic metadata for slices and strings, or static array field shape for sized array/SIMD-like layouts. `offset` wraps `offset_with_meta` for sized layouts, while `transmute` performs offset-zero layout replacement after checking equal size.

Field projection computes the field offset and field layout from `TyAndLayout`. Unsized fields reuse parent metadata and may require dynamic alignment from `size_and_align_from_meta`; packed ADTs cap that alignment. Unsupported extern-type field offset adjustment reports unsupported behavior.

Downcast projection changes only the layout to the selected enum variant and intentionally does not check that the variant is active. Index projection validates the index against static or dynamic length, computes byte offset with `compute_size_in_bytes`, and offsets to the element layout.

Subslice projection computes the resulting range, adjusts metadata for slices, constructs a new array type for array subslices, obtains the new layout, and offsets with the appropriate metadata. `project` dispatches MIR `PlaceElem` variants and turns `Deref` into `deref_pointer(base.to_op(...))`.

`project_array_fields` checks the final end offset once, then returns an `ArrayIterator` whose `next` calls use wrapping offsets because upfront validation already happened.

## Dependencies

- Depends on `MPlaceTy`, `OpTy`, `MemPlaceMeta`, `InterpCx`, `Machine`, `Scalar`, and interpreter error helpers.
- Uses `rustc_abi` field shapes, sizes, field indices, and variant indices.
- Uses `TyAndLayout` for layout computation and MIR projection enums for dispatch.
- Calls memory/operator helpers such as `compute_size_in_bytes`, pointer dereference helpers from `place.rs`, and metadata sizing logic from the broader interpreter context.

## Integration Points

- `place.rs`, `operand.rs`, and `ImmTy`/`OpTy` implement `Projectable`, making this file the common projection engine for both reading and writing.
- `step.rs` reaches projection indirectly through `eval_place`, `eval_place_to_op`, aggregate field writes, repeat writes, and pointer/reference evaluation.
- SIMD operations can project through `project_to_simd` to reuse array element logic.
- Downcast and field projection feed discriminant and aggregate handling in other interpreter modules.

## Risks

- Metadata propagation for unsized fields is delicate. Adding metadata where none existed, dropping metadata too early, or using stale metadata can produce invalid wide places.
- `project_downcast` intentionally does not verify the active variant; callers that require active-variant validation must perform it separately.
- Index and subslice overflow must be checked with target-size limits rather than host `usize` assumptions.
- `Projectable::transmute` is only valid for representations that support offset-zero layout replacement; immediate/operand implementations enforce stricter ABI compatibility.
- Deref projections depend on `to_op` not reading memory and on `deref_pointer` performing pointer interpretation correctly.

## Test/Build Signals

- Projection tests should cover struct/tuple fields, packed unsized tails, enum downcasts, arrays, slices, strings, constant indexes from start/end, subslices, SIMD projection, and deref projection.
- UB/unsupported tests should cover out-of-bounds indexes, raw slices with overflowing offsets, invalid dynamic metadata, and extern-type fields requiring unknown alignment adjustment.
- Debug assertions catch applying field projection to slices, projecting non-array indexes, metadata inconsistencies, and invalid transmute sizes.
