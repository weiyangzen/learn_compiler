# Research: sources/rust/compiler/rustc_type_ir/src/fast_reject.rs

## Purpose

`fast_reject.rs` provides conservative, allocation-light filters for deciding when two types or generic argument lists cannot possibly match. It is a performance layer for candidate lookup, method lookup, trait solving, and coherence: it may return "may unify" for cases that later fail, but it must not reject a case that real unification could accept.

## Important APIs/Data Structures

- `SimplifiedType<DefId>` is a compact outer-shape key for primitive types, ADTs, trait objects, closures, coroutines, function pointers, tuples by arity, aliases/placeholders, and error types.
- `TreatParams` controls whether parameters are treated as inference variables (`InstantiateWithInfer`) or rigid placeholders (`AsRigid`).
- `simplify_type(cx, ty, treat_params)` returns an optional `SimplifiedType`; `None` means the type is too flexible to key safely.
- `DeepRejectCtxt<I, INSTANTIATE_LHS_WITH_INFER, INSTANTIATE_RHS_WITH_INFER>` performs recursive "may unify" checks for types, consts, and generic args.
- Constructors `relate_rigid_rigid`, `relate_infer_infer`, and `relate_rigid_infer` encode the common parameter-treatment modes at the type level.

## Control Flow

`simplify_type` matches only the outer `TyKind`. Most rigid constructors map directly to a `SimplifiedType`; pattern types recurse through the base type; aliases and params depend on `TreatParams`; bound and inference types return `None`.

`DeepRejectCtxt::types_may_unify_inner` first treats flexible RHS forms, aliases, errors, bounds, and inference variables as possibly unifying. It then applies a fixed recursion-depth cutoff and structurally compares rigid LHS/RHS pairs. Generic argument lists recurse elementwise by kind, while consts use a shallow const comparison because the routine never recurses through const expressions.

## Dependencies

The module depends on the interner-agnostic `Ty`, `Const`, `GenericArg`, and `GenericArgs` traits from `inherent::*`, `TypeVisitableExt` for inference checks, `Mutability`, and core `TyKind`/`ConstKind` definitions re-exported through `crate as ty`.

## Integration Points

The simplified key is intended for hash-map indexing of impls or methods. `DeepRejectCtxt` is the preferred fast path when the caller has two concrete terms and wants a conservative rejection before full instantiation, probing, or relation. It integrates with the new trait solver through `Interner::next_trait_solver_globally`, which affects alias simplification in `TreatParams::AsRigid`.

## Risks

The main risk is unsound over-rejection: any new `TyKind`, const form, alias behavior, or parameter mode must remain conservative. The depth cutoff deliberately trades precision for performance and can return `true` for deeply nested mismatches. Alias handling is intentionally imprecise, and the comments call out that treating aliases as rigid is only correct after structural normalization.

## Test/Build Signals

Useful signals are trait solver, method lookup, coherence, and specialization tests that exercise overlapping impls, aliases with inference variables, fn pointers, dyn trait principals, const generics, coroutine/closure self types, and pattern types. Build failures should also catch missing match arms when type or const kinds are added.
