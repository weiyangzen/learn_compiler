# Research: sources/rust/src/tools/rust-analyzer/crates/hir-ty/src/next_solver/ty.rs

## Purpose
This file defines the core next-solver `Ty<'db>` wrapper and type-slice infrastructure. It provides constructors, predicates, primitive/layout helpers, callable extraction, builtin conversions, folding/visiting behavior, and the rustc type-ir `Ty` implementation for rust-analyzer.

## Important APIs/Data Structures
- `Ty<'db>` interns `TyKind<'db>` with cached flags and outer binder data.
- Constructors cover ADTs, params, placeholders, inference vars, primitives, boxes, arrays, refs, pointers, tuples, functions, closures, coroutines, aliases, dynamic types, and errors.
- `Tys<'db>` interns type slices.
- `ParamTy` stores type parameter id and index.
- `ErrorGuaranteed` marks error types.

## Control Flow
`Ty::new` interns a kind after computing flags. Helper methods classify and decompose types (`is_ref`, `as_adt`, `boxed_ty`, `tuple_fields`, `callable_sig`, `dyn_trait`), derive operations (`builtin_deref`, `builtin_index`, `strip_references`), or convert between builtin HIR types and rustc primitive kinds. Fold/visit implementations recursively traverse only child-bearing variants and preserve identity when the folded kind is unchanged.

## Dependencies
The module depends on HIR definition ids/generics, `HirDatabase`, `GenericPredicates`, rustc ABI/type-ir traits, next-solver `GenericArgs`, `AdtDef`, `AliasTy`, `Region`, `Const`, `Predicate`, and utility traits for integer/float/coroutine handling.

## Integration Points
Every solver type, predicate, normalization pass, inference result, and display path relies on this representation. `impl_trait_bounds` connects opaque/argument-impl-trait/coroutine types back to lowered predicates. `signature_unclosure` converts closure signatures into ordinary function signatures for callability.

## Risks
The wrapper uses unsafe lifetime transmutes for interning. Several paths panic or are unimplemented for unexpected forms (`discriminant_ty` on params/aliases/infer vars, non-tuple `tuple_fields`, fresh inference in sizedness). A suspicious panic string in `discriminant_ty` contains stray pasted text, indicating a low-level error path that deserves cleanup.

## Test/Build Signals
Tests throughout `hir-ty/src/tests` exercise this file by checking displayed types, adjustments, callable coercions, closure/coroutine behavior, unsizing, and error replacement. Build health depends on matching rustc type-ir trait contracts.
