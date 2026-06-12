# Research: sources/rust/src/tools/rust-analyzer/crates/hir-ty/src/lower/path.rs

## Purpose

`lower/path.rs` specializes `TyLoweringContext` for lowering HIR paths into type-system terms. It resolves type and value namespace paths, validates generic arguments on path segments, builds substitutions for generic definitions, lowers trait references, and translates associated type bindings into projection predicates.

## Important APIs/Data Structures

- `PathLoweringContext` tracks the active `TyLoweringContext`, diagnostic callback, path segments, and current segment index while lowering a path.
- `PathDiagnosticCallback` decouples lowering from the concrete diagnostic sink used by type lowering and inference.
- `resolve_path_in_type_ns`, `resolve_path_in_type_ns_fully`, and `resolve_path_in_value_ns` resolve paths and emit path-shape diagnostics such as generic arguments on modules, primitive types, `Self`, enum variants, statics, locals, and constants.
- `lower_partly_resolved_path`, `lower_ty_relative_path`, `select_associated_type`, `lower_path_inner`, and `lower_trait_ref_from_resolved_path` convert resolved items into `Ty` or `TraitRef` values.
- `substs_from_path`, `substs_from_path_segment`, and `substs_from_args_and_bindings` build `GenericArgs` in parent/Self/lifetime/type/const order.
- `GenericArgsLowerer` is a callback trait used by both path lowering and method confirmation to supply diagnostics and concrete lowering for lifetimes, types, consts, inferred arguments, parent arguments, and type-like consts.
- `TypeLikeConst` represents const generic arguments that were parsed as type syntax, currently `_` and paths.

## Control Flow

Path lowering starts by resolving the path against the resolver and recording which segment resolved. Module-prefix segments are checked for illegal generic arguments. The resolved item then flows through `handle_type_ns_resolution` or value-namespace checks, which either keep the resolution or replace it with an error path after diagnostics.

Resolved type paths are lowered according to their namespace variant. Generic parameters become type parameters, `Self` becomes the impl self type, ADTs and aliases instantiate their generic definition, builtins map directly to builtin types, and trait paths can become projection aliases when followed by one associated type segment. Relative paths such as `Self::Assoc` are selected through `select_associated_type`, which resolves shorthand associated types for type parameters or trait impl `Self`.

Generic argument lowering first validates counts for lifetime and type/const parameters, taking defaults, `infer_args`, GAT lifetime restrictions, parenthesized `Fn` sugar, and lifetime elision mode into account. It then walks provided arguments and expected parameters together, inferring elided lifetimes before type/const arguments, accepting type syntax that looks like a const for const parameters, reporting order mismatches, and filling omitted parameters with inference variables or defaults.

Associated type bindings from bounds are lowered by resolving the binding name in the trait and supertraits, splicing supertrait arguments with associated-type arguments, emitting projection equality predicates for `Assoc = Ty`, and adding predicates for `Assoc: Bound`.

## Dependencies

This file depends on HIR path and type-reference structures from `hir_def`, resolver namespace results, generics metadata, trait signatures and flags, `TyLoweringContext`, inference variables, diagnostics types, and `next_solver` terms such as `Ty`, `Const`, `Region`, `GenericArgs`, `TraitRef`, `AliasTy`, `AliasTerm`, `Clause`, and `Predicate`.

## Integration Points

The generic-argument lowering trait is reused by method confirmation for method-call turbofish arguments. Path lowering feeds the rest of `hir-ty` with instantiated ADT, alias, builtin, projection, and trait-reference types. Associated type binding lowering integrates with bound lowering by producing projection and associated-type-bound predicates with `GenericPredicateSource` metadata for diagnostics.

## Risks

Generic parameter ordering is subtle because parent parameters, optional trait `Self`, lifetimes, type parameters, const parameters, defaults, and elision all share one substitution vector. Diagnostics can drift from rustc behavior around const generics parsed as types, enum-variant generics, and generic arguments on value namespace items. Associated type projection construction currently splices substitutions after creating error placeholders for parent generics, which the comments identify as inefficient and easy to mishandle. Lifetime elision modes are temporarily swapped while lowering `Fn()` sugar and associated bindings, so failure to restore state would leak context into later lowering.

## Test/Build Signals

Useful signals include rust-analyzer type inference tests covering turbofish count/order errors, elided lifetime diagnostics in paths, `Fn()` trait sugar, const generic path arguments, `Self::Assoc`, generic associated types, associated type equality/bounds, enum variant generic placement, and paths resolved through both type and value namespaces. Build coverage should include `hir-ty` with the next-solver types because this file is wired directly to `GenericArgs`, `TraitRef`, and projection term construction.
