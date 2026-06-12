# Research: sources/rust/compiler/rustc_hir_typeck/src/coercion.rs

## Purpose

`coercion.rs` implements HIR type-checking coercions: converting an expression type to an expected type by adding adjustments, registering obligations, or computing a common supertype across multiple expressions. It covers reference reborrows, deref coercions, unsized coercions, function item and closure-to-function-pointer coercions, raw pointer coercions, never coercions, pin ergonomics, and experimental generic reborrow behavior.

The file also defines `CoerceMany`, the helper used by constructs such as match arms, `if` branches, loop breaks, and function returns to merge several expression types through coercion LUB.

## Important APIs/Data Structures

- `Coerce<'a, 'tcx>` is the internal coercion engine. It holds an `FnCtxt`, an `ObligationCause`, LUB mode, two-phase borrow policy, and whether `!` may coerce to any type.
- `CoerceResult<'tcx>` is an `InferResult` containing `(Vec<Adjustment<'tcx>>, Ty<'tcx>)`.
- `coerce_mutbls` enforces `&mut T` to `&T` compatibility while rejecting immutable-to-mutable coercion.
- `CoerceMaybePinnedRef<'tcx>` stores decomposed pinned or normal reference data used by pin-ergonomics coercions.
- `ForceLeakCheck` controls when `Coerce::unify_raw` forces a leak check around binder-heavy operations.
- `FnCtxt::coerce` is the public expression-coercion API for this module; it commits successful coercions, registers obligations, and records HIR adjustments.
- `FnCtxt::may_coerce`, `deref_steps_for_suggestion`, and `deref_once_mutably_for_diagnostic` provide side-effect-free diagnostic probes.
- `CoerceMany<'tcx>` accumulates expressions and computes their merged type.
- `can_coerce` is a public helper used by external tools such as Clippy.
- `CoerceVisitor` walks next-solver proof trees for unsized coercion viability.

## Control Flow

`FnCtxt::coerce` resolves the source type, builds a `Coerce` object, probes/commits `Coerce::coerce`, registers obligations, applies adjustments to the expression, and returns the target type unless the original expression type was already erroneous.

`Coerce::coerce` first shallow-resolves source and target. It handles `!` specially, falls back to coercion obligations for unresolved source inference variables, then tries unsized coercion inside a rollback snapshot. If unsizing fails, it dispatches by target type for raw pointers, references, pinned references, and generic reborrow. It then dispatches by source type for function items, function pointers, closures, ADT shared reborrow, or ordinary unification.

Reference coercion walks autoderef steps from the source reference, builds candidate autorefs to the target mutability and region policy, and unifies each candidate against the target. On success it emits deref adjustments plus an `Adjust::Borrow`.

Unsized coercion fast-rejects targets that cannot be RHS of `CoerceUnsized`, handles reference/raw-pointer reborrows before the unsize, creates a fresh coercion target, emits `PointerCoercion::Unsize`, and proves `Source: CoerceUnsized<Target>`. The old solver path manually processes a small FIFO queue of `CoerceUnsized`, `Unsize`, and alias-relate obligations; the new solver path records the obligation and uses `CoerceVisitor` over the proof tree to reject impossible unsizings.

Function item, function pointer, and closure coercions validate signatures, safety transitions, target-feature restrictions, intrinsic and force-inline exclusions, and absence of closure captures before emitting reification or closure-fn-pointer adjustments.

`try_find_coercion_lub` computes common supertypes across branches. It has special handling for function definitions and non-capturing closures so they can LUB as function pointers when direct LUB fails. Otherwise it tries coercing the new expression to the previous merged type, then previous expressions to the new type, applying adjustments to all affected expressions.

`CoerceMany::coerce_inner` handles the first expression against the initial expected type, later expressions through `try_find_coercion_lub`, and implicit forced-unit cases by equality. On failure it emits context-sensitive diagnostics for return, block tail, match arm, and if-expression coercion sites.

## Dependencies

This module depends on `rustc_middle::ty::adjustment` for the adjustment model (`Adjust`, `Adjustment`, `AutoBorrow`, `PointerCoercion`, `DerefAdjustKind`). It uses inference relation APIs (`sup`, `lub`, `eq`), trait obligations, selection, fulfillment-like evaluation, proof tree inspection, and lang items such as `Unsize`, `CoerceUnsized`, `Unpin`, `Sized`, `Reborrow`, and `CoerceShared`.

It imports diagnostic types from `rustc_errors` and `crate::errors::SuggestBoxingForReturnImplTrait`. It relies on many `FnCtxt` services: autoderef, adjustment recording, obligation registration, method/type probing, `typeck_results`, return coercion state, and error context reporting.

## Integration Points

Expression checking calls `FnCtxt::coerce` and demand logic calls it through `demand_coerce`. Branching constructs, return collection, loop breaks, and match arms use `CoerceMany`.

The module writes adjustments into type-check results; these adjustments guide later MIR lowering, borrow checking, and diagnostics. The decision to omit a no-op shared reborrow for `&T -> &T` is noted as affecting capture analysis and borrow checking.

Unsized coercions integrate with trait solving through `CoerceUnsized` and `Unsize` obligations. Function item coercion integrates with codegen attributes, target-feature safety, and intrinsic restrictions. RPIT boxing suggestions integrate with opaque return bounds and structured diagnostics in `errors.rs`.

## Risks

Coercion is hot and inference-sensitive. The file contains fast paths that may mask bugs but are used for performance, such as returning early when previous and new LUB types are identical.

Leak checking around binders is delicate. Function pointer coercions and LUB of closure/function signatures can produce confusing region errors if leak checks are changed.

Unsized coercion is solver-dependent and intentionally incomplete for ambiguous cases. Incorrectly committing an ambiguous unsize can add invalid adjustments; rejecting too much can cause regressions in coercion acceptance.

Adjustment recording has semantic effects beyond type checking, especially reborrows, never coercions, and deref/autoref chains. The `coerce_never` flag exists because HIR place/value distinctions are not precise enough for all `NeverToAny` coercions.

## Test/Build Signals

Relevant test signals include `tests/ui/coerce/*`, match/if branch LUB tests, closure and function item coercion to function pointers, raw pointer mutability coercions, unsized coercions to slices and trait objects, return-position `impl Trait` mismatch suggestions, pin ergonomics tests, never coercion tests, and old-vs-next trait solver comparisons.

Build signals should include compiler test suites that validate emitted HIR adjustments and diagnostics, not just type acceptance. Clippy-facing behavior also matters through the exported `can_coerce` helper.
