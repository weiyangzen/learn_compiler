# Research: sources/rust/compiler/rustc_const_eval/src/const_eval/dyn_trait.rs

## Purpose
This file writes runtime type-info structures for `dyn Trait` types during CTFE. It serializes principal trait predicates and auto traits into the `core::mem::type_info` data model used by type reflection intrinsics.

## Important APIs/Data Structures
- `write_dyn_trait_type_info` is the entry point on `InterpCx<CompileTimeMachine>`.
- `mk_dyn_principal_auto_trait_ty` builds a dynamic type containing one auto trait predicate while preserving binder variables.
- `write_dyn_trait_predicates_slice` allocates and fills the `DynTrait.predicates` slice.
- `write_dyn_trait_predicate` writes a `DynTraitPredicate`.
- `write_trait` writes the `Trait` structure with a `TypeId` and `is_auto` bit.

## Control Flow
The entry point partitions existential predicates into an optional principal trait, auto traits, and projections. It constructs a principal dyn type excluding auto traits, then iterates fields of the target `DynTrait` ADT and fills the `predicates` field. The predicates writer allocates an array, writes the principal entry first if present, writes each auto trait entry with `is_auto = true`, converts the allocation to immutable provenance, and writes a slice immediate to the destination.

## Dependencies
The file depends on `CompileTimeMachine`, `CtfeProvenance`, interpreter allocation/projection/write APIs, `ty::ExistentialPredicate`, `Ty::new_dynamic`, binder handling, and symbol names such as `predicates`, `trait_ty`, `ty`, and `is_auto`.

## Integration Points
`type_info.rs` calls `write_dyn_trait_type_info` from `write_type_info` when it sees `ty::Dynamic`. `machine.rs` CTFE intrinsics such as `type_of` can trigger this when asking for type information about dynamic trait types.

## Risks
The implementation recognizes only the expected field names and span-bugs on unknown fields, so it is tightly coupled to the core `type_info` layout. Projection predicates are included in the principal dyn type but otherwise not independently represented. Any changes to dyn predicate ordering, binder semantics, or `TypeId` computation can affect emitted type information.

## Test/Build Signals
Relevant signals are tests for `type_of`/type-info on `dyn Trait`, supertraits, auto traits, projections, and lifetimes under binders. Build signals include missing `sym::*` fields or changed `core::mem::type_info` ADT definitions.
