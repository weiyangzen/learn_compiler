# Research: sources/rust/compiler/rustc_next_trait_solver/src/delegate.rs

## Purpose

`delegate.rs` defines `SolverDelegate`, the bridge between the generic next trait solver and a concrete inference context/interner implementation. It exposes the operations the solver cannot implement generically inside this crate.

## Important APIs and Data Structures

- `SolverDelegate` is a trait requiring `Deref<Target = Self::Infcx>`.
- Associated types `Infcx` and `Interner` tie the delegate to `InferCtxtLike` and `Interner`.
- Required methods cover canonical query construction, fast-path goal evaluation, fresh variable creation, leak checking, const evaluation, well-formedness obligations, region constraints, canonical instantiation, hidden opaque bounds, eligible associated item lookup, and transmutability.
- The default `cx()` method delegates to the underlying inference context.

## Control Flow

Solver code calls `SolverDelegate` whenever it needs context-specific behavior. Canonical query entry uses `build_with_canonical()`. Candidate evaluation can ask `compute_goal_fast_path()` before deeper solving. Canonical response application uses `instantiate_canonical()` and `instantiate_canonical_var()`. Normalization, opaque handling, and built-in trait solving call delegate hooks for const evaluation, hidden type bounds, associated item selection, leak checking, and transmute checks.

## Dependencies

The trait depends on `rustc_type_ir` solve types such as `Goal`, `Certainty`, `NoSolution`, `VisibleForLeakCheck`, `FetchEligibleAssocItemResponse`, and canonical data. It also depends on `InferCtxtLike`, `Interner`, and `TypeFoldable`.

## Integration Points

This trait is implemented outside this crate by the concrete compiler inference context wrapper. All generic modules in `canonical`, `normalize`, `resolve`, `coherence`, and `solve` use it to stay independent of `rustc_middle` while still performing compiler-specific actions.

## Risks

The trait is a contract boundary. If implementations instantiate canonical variables with the wrong universe mapping, report incomplete region constraints, or return inconsistent associated item eligibility, solver behavior becomes unsound or unstable. Several methods are marked as temporary because logic still lives in other compiler crates, so interface churn is expected.

## Test and Build Signals

Signals include compilation of the concrete delegate implementation, passing next-solver trait tests, leak-check and region-constraint tests, opaque type tests, const-eval-dependent solver tests, transmute tests, and canonical query tests that exercise both construction and response instantiation.
