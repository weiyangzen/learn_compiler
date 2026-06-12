# Research: sources/rust/src/tools/rust-analyzer/crates/hir-ty/src/next_solver/def_id.rs

## Purpose
This file defines the definition-id bridge used by rust-analyzer's next trait solver. `SolverDefId` is the central local definition identifier exposed to `rustc_type_ir`, with wrappers for traits, aliases, opaques, callables, impls, and associated term ids.

## Important APIs and Data Structures
- `Ctor` distinguishes struct and enum-variant constructor callable ids.
- `SolverDefId` covers ADTs, functions, consts, impls, builtin derive impls, statics, traits, type aliases, interned closures/coroutines/opaques, enum variants, anonymous consts, and constructors.
- `TermId` groups `TypeAliasId` and `ConstId` for APIs that operate on associated terms.
- Wrapper newtypes such as `TraitIdWrapper`, `TypeAliasIdWrapper`, `OpaqueTyIdWrapper`, `CallableIdWrapper`, `GeneralConstIdWrapper`, and `AnyImplId` adapt rust-analyzer ids to `rustc_type_ir::inherent::DefId`.
- `declare_id_wrapper!` and `declare_ty_const_pair!` generate conversion and `DefId` implementations.

## Control Flow
Most logic is conversion flow. `From` impls widen rust-analyzer ids into `SolverDefId`; `TryFrom<SolverDefId>` narrows back to specific id families and returns `Err(())` for unsupported variants. The manual `Debug` implementation uses `DbInterner::conjure()` to reach the database and print stable human-readable names from signatures or variant metadata.

## Dependencies
The file depends on `hir_def` id types and signature queries, `crate::db` interned ids and general const ids, `InferBodyId`, `stdx::impl_from`, and `rustc_type_ir::inherent::DefId`.

## Integration Points
`SolverDefId` is consumed by generic lookup, callable handling, trait solving, opaque type handling, and proof/debug output. The `DefId` impls are the trait-solver-facing contract that marks these ids as local and supplies local forms through `as_local`.

## Risks
The main risk is conversion drift: adding a new rust-analyzer id kind requires updating widening, narrowing, debug output, and relevant wrappers consistently. `Debug` unwraps enum variant names and uses a conjured interner, so malformed ids or missing database context can cause panics in diagnostic paths. Constructor ids are deliberately separate from ADT/variant ids; confusing those paths can break callable lookup.

## Test and Build Signals
Build failures will usually appear as missing match arms or unsatisfied `DefId` trait bounds after id model changes. Behavioral regressions are likely to surface in trait solving, generic argument construction, callable resolution for constructors, and diagnostics that format solver ids.
