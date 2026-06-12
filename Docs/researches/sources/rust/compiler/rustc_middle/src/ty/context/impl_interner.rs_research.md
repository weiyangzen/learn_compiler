# Research: sources/rust/compiler/rustc_middle/src/ty/context/impl_interner.rs

## Purpose
This file adapts `TyCtxt<'tcx>` to the generic `rustc_type_ir::Interner` trait. It is the bridge that lets type-ir, trait solving, canonicalization, and generic lowering code operate over rustc_middle's concrete type, const, region, predicate, solver, and definition representations.

## Important APIs/Data Structures
- `impl Interner for TyCtxt<'tcx>` maps associated types such as `Ty`, `Const`, `Region`, `GenericArg`, `GenericArgs`, `Predicate`, `Clause`, `AdtDef`, `ExternalConstraints`, `CanonicalVarKinds`, and many DefId role aliases.
- The implementation delegates construction to `TyCtxt` methods such as `mk_args`, `mk_canonical_var_kinds`, `mk_external_constraints`, `mk_predefined_opaques_in_body`, and query methods like `generics_of`, `type_of`, `adt_def`, and `predicates_of`.
- Alias-kind helpers convert `DefKind` into `AliasTyKind` or `AliasTermKind`.
- Solver cache hooks expose global new-solver caches and tracked query-task data.
- A language item map macro relates type-ir solver lang items to rustc HIR lang items.

## Control Flow
Most methods are thin adapters: the trait method receives generic type-ir inputs and calls the corresponding `TyCtxt` method. Some methods inspect `DefKind` to classify associated types, associated consts, opaque types, type aliases, free consts, or inherent associated items. Solver-related methods lock global caches or run work under a dependency graph anonymous task. Construction methods preserve interning by routing all lists and solver data through `TyCtxt`.

## Dependencies
This file depends on `rustc_type_ir` traits and solver abstractions, HIR definition kinds and language items, dep graph types, canonical variable kinds, trait solver query result structures, and core ty aliases from `crate::ty`. It also reaches into `crate::traits::solve` and `crate::traits::cache::WithDepNode`.

## Integration Points
The implementation is consumed by generic algorithms in `rustc_type_ir`, especially trait solver, folding/visiting infrastructure, canonicalization, fast rejection, and inherent type-ir helpers. It must stay synchronized with concrete definitions in `context.rs`, `generic_args.rs`, `generics.rs`, and the Rust HIR definition model.

## Risks
Incorrect associated-type mappings can make generic type-ir code treat a rustc_middle value as the wrong kind. Alias classification is particularly sensitive to `DefKind` parent relationships for inherent associated items. Cache hooks must avoid dependency tracking mistakes. The bridge is broad, so adding a new type-ir associated type or lang item requires updating this file consistently.

## Test/Build Signals
Compiler build errors will catch missing trait items quickly. Behavioral signals are trait solver tests, coherence tests, associated type/const UI tests, opaque type tests, and incremental dependency tests. New-solver-specific regressions often point to cache or lang-item adapter mistakes here.
