# Research: sources/rust/compiler/rustc_codegen_ssa/src/mir/place.rs

## Purpose
This file lowers MIR places into backend-addressable locations for SSA codegen. It models typed and untyped memory locations, handles projections through fields, dereferences, array indices, downcasts, and unsized metadata, and emits enum discriminant stores.

## Important APIs/data structures
`PlaceValue<V>` stores the raw pointer `llval`, optional metadata `llextra`, and known `Align`. `PlaceRef<'tcx, V>` combines a `PlaceValue` with `TyAndLayout`. Key methods include `alloca`, `alloca_unsized_indirect`, `len`, `project_field`, `project_index`, `project_downcast`, `project_type`, `storage_live`, `storage_dead`, and `codegen_set_discr`. `FunctionCx::codegen_place` is the main MIR projection lowering entry point. `codegen_tag_value` computes stored tag values for direct and niche-encoded variants.

## Control flow
Codegen starts by choosing a local base from `LocalRef::Place`, `UnsizedPlace`, or an indirect operand. It then iterates MIR projection elements and updates the current `PlaceRef`. Field projection normally adds a static offset, but DST fields compute dynamic alignment and adjust offsets at runtime. Index projection computes element GEPs and alignment restrictions. Discriminant codegen calls `codegen_tag_value`; uninhabited variants emit `abort`, variants with stored tags write a field, and single/niched untagged variants do nothing.

## Dependencies
The file depends on MIR place/type APIs, `rustc_abi` layout components, `TyAndLayout`, `Scalar`, `FunctionCx`, `LocalRef`, `OperandValue`, `size_of_val::size_and_align_of_dst`, and the backend `BuilderMethods`/`CodegenMethods` traits.

## Integration points
`rvalue.rs` uses `PlaceRef` for aggregate construction, transmutes, reference creation, and destination stores. `statement.rs` routes assignments and storage markers through these APIs. Backend implementors provide pointer arithmetic, allocations, constants, loads, stores, and lifetime intrinsics through the trait layer.

## Risks
DST offset math is sensitive to packed representation, metadata propagation, and dynamic alignment. Niche tag arithmetic must wrap and mask to the niche field size. Incorrect `llextra` handling can turn thin and wide pointers into miscompiled values. Alignment uses the actual place alignment, not just the type layout, which is easy to misuse.

## Test/build signals
Relevant signals include compiler tests for enum niche layouts, packed DST tail fields, slices/str projections, `StorageLive`/`StorageDead` lifetime emission, MIR codegen assertions, and backend test suites that compare LLVM/GCC IR behavior for wide pointer and discriminant handling.
