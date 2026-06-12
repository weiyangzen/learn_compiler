# Research: sources/rust/compiler/rustc_public/src/ty.rs

## Purpose

`ty.rs` defines the stable public type-system model used by `rustc_public`: interned type and constant handles, type kinds, regions, generic arguments, function signatures, ADT/trait/impl wrappers, allocations, predicates, associated items, and vtable entries.

## Important APIs and Data Structures

- `Ty`, `TyConst`, `MirConst`, `Span`, and `VariantIdx` are indexed handles backed by `ThreadLocalIndex` and `IndexedVal`.
- `Ty::from_rigid_kind`, `try_new_array`, `new_ptr`, `new_ref`, `new_tuple`, `new_box`, scalar constructors, `kind()`, and `layout()` are the main construction/query APIs.
- `TyKind` separates rigid types, aliases, parameters, and bound types; `RigidTy` covers primitives, ADTs, functions, closures, coroutines, pointers, arrays, tuples, dynamic trait objects, and witnesses.
- Definition wrappers such as `FnDef`, `AdtDef`, `TraitDef`, `ImplDef`, `ForeignDef`, `ConstDef`, and `AssocDef` expose targeted queries through `with(|cx| ...)`.
- `GenericArgs`, `GenericArgKind`, `Binder`, `EarlyBinder`, `TraitRef`, predicates, `Allocation`, `ConstantKind`, and `VtblEntry` model generic, constant, trait, memory, and dispatch metadata.

## Control Flow

Most public methods are thin stable facades that delegate into the current compiler context via `with`. Constructors create stable handles by asking the context to intern or synthesize internal rustc values. Query methods decode the stable wrapper into context operations, for example `FnDef::body()` checks availability before returning MIR, `AdtDef::variants_iter()` builds `VariantDef` values from `VariantIdx`, and `TraitRef::vtable_entry()` forwards to vtable queries.

Type helper methods are mostly structural pattern matches over `TyKind` and `RigidTy`. Allocation readers validate size, initialization, and bounds before decoding target-endian integers and booleans.

## Dependencies

This file depends on stable ABI and MIR modules, crate definition macros, `serde::Serialize`, `MachineInfo`, MIR allocation integer readers, mono `Instance`/`StaticDef`, and the global `with` compiler-context hook.

## Integration Points

The conversion layer maps rustc internals into these types and maps some of these types back to rustc internals. Visitors traverse these structures through the `visitor.rs` traits. Bridge tables use the indexed handle implementations to preserve identity for interned types, constants, spans, layouts, and variants.

## Risks

Many methods depend on an active compiler context and will fail outside that context. Indexing `GenericArgs` by `ParamTy` or `ParamConst`, `expect_ty`, `expect_const`, and `TraitRef::self_ty` panic on mismatched argument shapes. `Region` and allocation/provenance data are stable approximations of internal rustc semantics, so lossy conversion can matter for advanced analyses.

## Test and Build Signals

Useful signals include building `rustc_public`, exercising stable type construction and `kind()` round trips, querying ADT variants and fields, verifying function signatures and bodies, decoding initialized and uninitialized allocations, and checking serialization of indexed handles.
