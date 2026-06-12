# Research: sources/rust/src/tools/rust-analyzer/crates/hir-ty/src/tests/traits.rs

## Purpose

This file is the main trait-system inference test suite for `hir-ty`. It validates how rust-analyzer infers and normalizes types involving trait obligations, associated types, async/try/operator traits, deref, impl Trait, dyn Trait, supertraits, Fn and AsyncFn traits, object safety-like object composition, GATs, built-in traits, local/foreign impl coherence behavior, and new-solver regressions.

The tests are fixture-driven and cover both positive inference results and expected mismatch diagnostics.

## Important APIs and Data Structures

- `check_types` validates inline type markers.
- `check_infer` compares full expression inference snapshots.
- `check_infer_with_mismatches` checks inference output plus expected type mismatch diagnostics.
- `check_no_mismatches` asserts valid fixtures produce no mismatch diagnostics.
- `check` validates annotated fixture comments for type and diagnostic output.
- `infer_with_mismatches` is imported for cases needing lower-level mismatch access.
- Fixtures define local traits, impls, associated types, projection bindings, generic bounds, dyn trait objects, function traits, async function traits, GATs, operator traits, standard-library-like minicore traits, and multi-file crate setups.

Expected data is expressed through inline `//^` markers, `expect!` snapshots of inferred expression ranges, and explicit diagnostic comments.

## Control Flow

Every `#[test]` creates a self-contained Rust fixture and dispatches it through a harness helper. The harness parses and lowers the fixture, constructs the trait and impl environment, runs type inference and trait solving, then compares the observed types or diagnostics to the expected annotations.

The file starts with async and `await` behavior, `IntoFuture`, `Try`, for-loop desugaring, operator traits, and inference from trait bounds. It then exercises associated type projection, const bodies, tuple struct calls, indexing, deref, obligations from function/method/impl clauses, generic parameter environments, argument and return-position `impl Trait`, dyn trait handling, supertrait method resolution, Fn trait calls, closures, constructor-as-Fn behavior, unselected projections, inline associated type bounds, built-in traits such as `Copy` and `Sized`, trait objects, GATs, default associated types, auto trait bounds, AsyncFn traits, and numerous regression tests.

Negative or partially-supported paths use mismatch-aware helpers; valid trait-solving scenarios use `check_types`, `check_infer`, or `check_no_mismatches`.

## Dependencies

The file imports `expect_test::expect`, `crate::tests::infer_with_mismatches`, and sibling helpers from the `hir-ty` test module. Fixture dependencies include minicore items for futures, async function traits, try/result/from, iterators, unary and indexing operators, deref/deref-mut, fn traits, copy/clone/default, sized/unsize/coerce-unsized/dispatch-from-dyn, send/sync, and other lang-item-like traits.

The behavior under test depends on trait lowering, parameter environment construction, method resolution, associated type normalization, projection equality, obligation registration, builtin impl generation, object type canonicalization, impl Trait capture and reveal behavior, closure kind inference, async desugaring, and the next trait solver.

## Integration Points

- Serves as high-level regression coverage for `traits.rs`, method resolution, lower/supertrait computation, coercion, autoderef, closure inference, and associated type normalization.
- Exercises crate fixture directives and minicore integration for trait-dependent syntax.
- Validates that inference records obligations during path, method, operator, borrow, and async call inference.
- Covers interactions between dyn trait normalization and supertrait projection elaboration.
- Checks compatibility of new solver behavior through explicit crash/regression tests.

## Risks

- The file couples many independent trait features, so solver changes can produce broad expectation churn.
- Some tests intentionally encode current solver limitations or FIXME behavior; blindly updating expectations can mask regressions.
- Trait object ordering, duplicate auto trait handling, and projection-bound normalization are sensitive to canonicalization details.
- AsyncFn, GAT, RPIT, nested impl Trait, and dyn trait cases depend on evolving Rust semantics and rust-analyzer's solver migration.
- Snapshot ranges and fixture text are brittle; even non-semantic fixture edits can invalidate `expect!` outputs.

## Test/Build Signals

Passing all `#[test]` functions in this file is the primary signal that trait inference remains stable. Useful signals include exact inline marker matches for projections and dyn traits, stable `expect!` snapshots for full inference, absence of diagnostics in no-mismatch cases, and preservation of expected errors in mismatch tests. Build success additionally confirms all harness imports and feature fixtures remain valid.
