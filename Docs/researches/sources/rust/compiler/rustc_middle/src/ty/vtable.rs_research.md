# Research: sources/rust/compiler/rustc_middle/src/ty/vtable.rs

## Purpose
This file defines MIR/const-eval representation support for vtable entries and builds cached vtable allocations for trait objects and raw dyn metadata.

## Important APIs/data structures
`VtblEntry<'tcx>` models common metadata entries (`MetadataDropInPlace`, `MetadataSize`, `MetadataAlign`), non-dispatchable slots (`Vacant`), method function pointers, and supertrait vtable pointers (`TraitVPtr`). `TyCtxt::COMMON_VTABLE_ENTRIES` is the three-entry common vtable header. Public index constants identify the drop, size, and align slots. `vtable_min_entries` estimates the minimum vtable size from supertrait definitions.

## Control flow
`vtable_allocation_provider` receives a concrete type and optional existential trait ref. If a trait is present, it builds an erased concrete trait ref and asks `tcx.vtable_entries`; otherwise it uses only the common header. It verifies the entry count against `vtable_min_entries`, computes layout for the concrete type, creates an immutable pointer-aligned allocation, then writes each scalar entry: null or drop glue pointer, size, align, method pointer, or recursively obtained supertrait vtable pointer. Vacant entries remain uninitialized.

## Dependencies
The file depends on CTFE allocation primitives, pointer/scalar encoding, layout queries, `Instance::resolve_drop_glue`, vtable entry queries, trait supertrait elaboration, and target pointer size/alignment.

## Integration points
Trait object layout, const evaluation, codegen, and interpreter metadata all depend on this allocation provider. The returned `AllocId` is internal vtable memory; interpreted values should refer to `GlobalAlloc::VTable` rather than directly using this internal allocation.

## Risks
The minimum-entry approximation must stay aligned with actual vtable entry generation because layout uses it before full allocation. Unsized concrete types are rejected. Drop entries depend on `needs_drop` and fully monomorphized layout. Recursive supertrait vtable pointers can amplify mistakes in trait-ref erasure.

## Test/build signals
Relevant tests include trait object method dispatch, dyn upcasting, supertraits, drop glue in vtables, zero-drop types with null drop slots, CTFE/interpreter tests involving dyn values, and layout assertions for `&dyn Trait`.
