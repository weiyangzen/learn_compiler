# Research: sources/rust/compiler/rustc_hir_analysis/src/hir_ty_lowering/bounds.rs

## Purpose

`bounds.rs` lowers HIR generic bounds and associated item constraints into `rustc_middle::ty` clauses. It also injects implicit sizedness/default trait bounds, validates relaxed `?Trait` bounds, supports return type notation, lowers associated type/const equality and bound constraints, and rejects generic or escaping bound variables in associated const binding types.

## Important APIs and Data Structures

- `CollectedBound` and `CollectedSizednessBounds` summarize whether positive, relaxed, or negative bounds were written for `Sized`, `MetaSized`, `PointeeSized`, or default traits.
- `add_implicit_sizedness_bounds`, `add_default_traits`, and `add_default_trait` add implicit `Sized`, `MetaSized`, or experimental default trait obligations when the user has not written an explicit bound.
- `lower_bounds` lowers `hir::GenericBound` values into `(ty::Clause, Span)` pairs for trait and outlives predicates while honoring `PredicateFilter`.
- `lower_assoc_item_constraint` lowers associated item equality and bound syntax, including associated const binding type checks, duplicate detection, supertrait upcasting, projection predicates, return type notation equality rejection, and nested associated type bounds.
- `lower_ty_maybe_return_type_notation` and `lower_return_type_notation_ty` construct alias projections for `Trait::method(..)` return type notation on RPITIT/AFIT methods.
- `check_assoc_const_binding_type` and `GenericParamAndBoundVarCollector` enforce the temporary restriction against early-bound or escaping late-bound generic parameters in associated const binding types.

## Control Flow

Implicit bound insertion first scans HIR bounds and relevant where-clause predicates for explicit sizedness/default trait bounds. Trait definitions get default `MetaSized` unless they are auto traits or `PointeeSized`; type parameters, opaque types, and associated types get default `Sized`; `?Sized` can cause an explicit `MetaSized` bound when no other sizedness bound exists. Duplicate relaxed bounds are grouped by trait `DefId` and reported as E0203.

`lower_bounds` iterates each HIR bound. Trait bounds dispatch to `lower_poly_trait_ref`; lifetime outlives bounds lower lifetimes and build `TypeOutlives` clauses; `use` bounds are intentionally ignored at the type layer. Predicate filters can skip non-relevant bounds, such as only keeping traits defining a requested associated item or only keeping `[const]` bounds.

`lower_assoc_item_constraint` identifies the constraint kind as type, const, or function return type notation, finds the trait that defines the associated item, probes the item, checks duplicates, builds the projection term, and then lowers either an equality predicate or nested bounds on the projected associated type. Equality constraints validate late-bound regions and reject non-`type const` associated constants when required by feature state. Bound constraints recurse through `lower_bounds` using the projection alias as the bounded self type.

Return type notation lowering handles fully qualified and type-relative paths, resolves the trait ref, extends binders with method lifetime parameters, rejects illegal type/const parameters on notation, verifies that the function returns an RPITIT/AFIT projection, and shifts bound variables before producing the alias type.

## Dependencies

The file depends on `rustc_hir` bounds, trait refs, associated item constraints, and where predicates; `rustc_middle::ty` binders, clauses, predicates, aliases, visitors, and lang items; `rustc_trait_selection::traits` for supertrait elaboration; `rustc_errors` for E0203/E0582 and custom errors; `FxIndexMap`, `FxIndexSet`, and `SmallVec` for deterministic grouping; and sibling `hir_ty_lowering` traits/enums such as `HirTyLowerer`, `PredicateFilter`, `ImpliedBoundsContext`, and `OverlappingAsssocItemConstraints`.

## Integration Points

Generic collection, item bound collection, trait object lowering, associated type probing, return type notation lowering, and well-formedness checking all consume the clauses produced here. `dyn_trait.rs` reuses the associated item constraint and bound lowering paths for object predicates. `errors.rs` supplies diagnostics for unresolved associated items, missing self types, and return type notation failures. Lang item dependencies mean changes here affect core Rust semantics for `Sized`, `MetaSized`, `PointeeSized`, default traits, associated type bounds, and RPITIT notation.

## Risks

Binder handling is high risk: projection terms, nested associated type bounds, return type notation, and late-bound region validation must agree with resolve-bound-vars and trait selection. Sizedness defaults are feature- and lang-item-sensitive; adding or skipping an implicit bound in the wrong context can change trait object or auto trait semantics. Associated const binding restrictions are intentionally temporary and can reject code that might be accepted under future const generic features. Duplicate detection and span selection must avoid double-reporting when trait aliases elaborate to the same projection.

## Test and Build Signals

Signals include UI tests for `?Sized`, duplicate relaxed bounds, default trait bounds, associated type and const bindings, return type notation, late-bound region E0582, trait alias expansion, and `type const` feature behavior. Build signals are successful `rustc_hir_analysis` compilation and passing compiler UI suites around HIR type lowering, associated type bounds, RPITIT/AFIT, and dyn trait object predicates.
