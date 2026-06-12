# Research: sources/rust/compiler/rustc_type_ir/src/infer_ctxt.rs

## Purpose

`infer_ctxt.rs` defines the interner-agnostic interface for inference contexts and models the compiler's current typing mode. It is the bridge between type IR, the trait solver, region constraints, opaque type storage, universes, and raw unification operations.

## Important APIs/Data Structures

- `TypingMode<I, S>` captures solver/type-checking phases: `Coherence`, `Analysis`, `Borrowck`, `PostBorrowckAnalysis`, `PostAnalysis`, and `ErasedNotCoherence`.
- `CantBeErased`, `MayBeErased`, and sealed `TypingModeErasedStatus` encode whether erased typing modes are allowed in an API.
- `TypingModeEqWrapper<I>` supplies explicit equality/hash behavior where cache keys require it, while discouraging direct equality on `TypingMode`.
- `TypingMode` helpers include `is_coherence`, `is_erased_not_coherence`, `assert_not_erased`, `non_body_analysis`, `typeck_for_body`, `analysis_in_body`, `borrowck`, and `post_borrowck_analysis`.
- `InferCtxtLike` is the broad trait for inference context operations.
- `may_use_unstable_feature` checks explicit feature bounds and typing-mode-dependent crate feature availability.

## Control Flow

Typing-mode construction delegates to the interner for opaque types defined by a body. Equality is implemented only on `TypingModeEqWrapper` through an exhaustive match. `may_use_unstable_feature` first scans caller bounds for `ClauseKind::UnstableFeature`, then matches on non-erased typing mode: analysis-like modes consult crate features, while post-analysis assumes unstable feature bounds may hold.

`InferCtxtLike` itself is a contract rather than an algorithm. Its methods cover universe creation, placeholder assumptions, solver region constraints, variable roots and opportunistic resolution, binder instantiation, raw unification, opaque type storage, probes, and region/hidden type registration.

## Dependencies

The module depends on `TypeFoldable`, interner traits, relation traits such as `PredicateEmittingRelation`, `VisibleForLeakCheck`, region constraint types, and the predicate/feature abstractions from this crate.

## Integration Points

Trait solver and type-checking code use `InferCtxtLike` to remain independent of rustc_middle's concrete inference context. Typing modes influence opaque normalization, specialization visibility, coherence completeness, codegen behavior, canonicalization erasure, and unstable feature-bound handling.

## Risks

Typing modes are intentionally subtle. Adding a new mode or changing opacity semantics requires auditing exhaustive matches; using `TypingModeEqWrapper` casually can hide those audits. `assert_not_erased` panics if called in a solver path where erasure is possible. The large `InferCtxtLike` surface also means interner implementations must keep raw unification, universes, and opaque storage coherent.

## Test/Build Signals

Strong signals include solver tests for coherence, specialization, opaque types in typeck/borrowck/codegen, unstable feature bounds, higher-ranked goals, universe leaks, and hidden type registration. Compile-time exhaustiveness in typing mode matches is an important maintenance signal.
