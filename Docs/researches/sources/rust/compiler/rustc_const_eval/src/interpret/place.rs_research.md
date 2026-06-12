# Research: sources/rust/compiler/rustc_const_eval/src/interpret/place.rs

## Purpose

`place.rs` implements interpreter places: typed destinations that can be written to, dereferenced, projected, allocated, and converted to operands or pointer values. It is the write-side companion to `operand.rs`.

The central optimization is that sized locals can remain allocation-free as immediate local values until address-taking, projection, unsized storage, or copying semantics force them into memory.

## Important APIs/Data Structures

- `MemPlaceMeta<Prov>` stores wide-place metadata: `Meta(Scalar)` for slices/trait objects or `None` for sized and extern types.
- Private `MemPlace<Prov>` stores a maybe-provenance pointer, metadata, and cached misalignment state.
- `MPlaceTy<'tcx, Prov>` is a typed memory place with layout and public pointer/reference helpers.
- Private `Place<Prov>` is either `Ptr(MemPlace)` or `Local { local, offset, locals_addr }`.
- `PlaceTy<'tcx, Prov>` pairs a `Place` with layout and represents evaluated MIR destinations.
- `Writeable` abstracts values that can become a `PlaceTy` and can be forced into an `MPlaceTy`.
- Core APIs include `ptr_to_mplace`, `ptr_to_mplace_unaligned`, `imm_ptr_to_mplace`, `mplace_to_imm_ptr`, `deref_pointer`, `local_to_place`, `eval_place`, `write_immediate`, `write_scalar`, `write_pointer`, `write_uninit`, `clear_provenance`, `copy_op`, `copy_op_allow_transmute`, `copy_op_no_validate`, `force_allocation`, `allocate`, `allocate_dyn`, `allocate_bytes_dedup`, `allocate_str_dedup`, and `raw_const_to_mplace`.

## Control Flow

MIR place evaluation starts with `local_to_place` and then applies each projection through the generic `project` machinery. Sized locals produce `Place::Local`; unsized locals must already be indirect memory places. Debug checks compare the final layout with the MIR place type.

Writing an immediate first tries `as_mplace_or_mutable_local`. A whole, unprojected, immediate local can be updated in place and reported through `Machine::after_local_write`; projected locals or memory places go through `write_immediate_to_mplace_no_validate`, which writes scalar/scalar-pair/uninit bytes into an allocation.

Copying uses `copy_op_inner`. It performs the raw copy first, then validates the destination and, if source and destination types differ, validates through the source layout as well. `copy_op_no_validate` selects a fast immediate path when the source layout has no padding, and a memory-copy path when padding or non-immediate data requires preserving byte/init/provenance state.

`force_allocation` turns an optimized local into stack memory. It allocates storage for the whole local, preserves the old immediate if initialized, calls `Machine::after_local_moved_to_memory`, rewrites the local as `Operand::Indirect`, then applies any stored projection offset.

Pointer/place conversions are symmetric: `imm_ptr_to_mplace` turns a pointer immediate into an `MPlaceTy`; `mplace_to_imm_ptr` packages an `MPlaceTy` pointer plus metadata into an immediate pointer value.

## Dependencies

- Depends on `operand.rs` for `Immediate`, `ImmTy`, `OpTy`, and private `Operand`.
- Depends on `projection.rs` for `Projectable` and `OffsetMode`.
- Depends on `memory.rs` for allocation, allocation access, byte copying, alignment checks, and global byte/string allocation.
- Depends on `stack.rs` local states via `frame().locals` and machine local hooks.
- Uses `TyAndLayout`, MIR places/projections, `BackendRepr`, and interpreter validity checks.

## Integration Points

- `step.rs` writes rvalues, references, aggregates, repeats, calls, and discriminants through `PlaceTy` and `Writeable`.
- `operand.rs` calls `place_to_op` and uses `PlaceTy` projections to avoid unnecessary memory reads.
- `projection.rs` implements a shared projection interface for `PlaceTy`, `MPlaceTy`, and `OpTy`.
- `memory.rs` provides the actual allocation views used by `get_place_alloc` and `get_place_alloc_mut`.
- `Machine` hooks observe local writes, retagged reference writes via validation, and locals moved from optimized representation into memory.

## Risks

- `PlaceTy` for locals is only valid relative to the current stack frame; retaining it across calls, returns, or stack switches can point at the wrong local buffer.
- The fast immediate copy path must respect padding and scalar-pair ABI offsets. Incorrect layout compatibility decisions can preserve invalid provenance or lose padding resets.
- Validation is optional per machine and layout. Paths using `*_no_validate` must be followed by explicit validation when needed.
- Misalignment is cached in `MemPlace` when the place is created; access paths must check it after bounds checks for the intended diagnostic order.
- Unsized locals cannot be represented as `Place::Local`; dropping metadata or forcing the wrong allocation shape breaks slice/trait-object behavior.

## Test/Build Signals

- Size assertions guard `MemPlaceMeta`, `MemPlace`, `MPlaceTy`, `Place`, and `PlaceTy` sizes on 64-bit targets.
- Tests should exercise optimized locals, address-taking that forces allocation, projected local writes, unsized locals, wide pointers, scalar-pair writes, transmute copies, aggregate copies with padding, uninit writes, and provenance clearing.
- UB tests should cover misalignment, out-of-bounds accesses through places, invalid uninit scalar reads after writes, and mismatched copy layouts.
- Debug assertions detect invalid ABI matches, stale local-buffer addresses, unexpected unsized locals, and projection size violations.
