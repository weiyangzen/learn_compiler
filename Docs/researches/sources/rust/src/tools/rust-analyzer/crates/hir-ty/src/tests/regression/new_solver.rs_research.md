# Research: sources/rust/src/tools/rust-analyzer/crates/hir-ty/src/tests/regression/new_solver.rs

## Purpose
This file is the regression suite for hir-ty behavior under the newer trait solver. It captures issue reductions where trait solving, projection normalization, opaque types, object metadata, async/future desugaring, const generics, and super-predicate elaboration previously produced unknown types, mismatches, hangs, or incorrect method resolution.

## Important APIs/Data Structures
- `check_infer` validates full inferred expression snapshots.
- `check_types` validates selected inferred types.
- `check_no_mismatches` asserts that accepted solver scenarios produce no type mismatch diagnostics.
- `expect!` stores detailed snapshots for solver-sensitive reductions.
- Fixtures use minicore modules for iterator, pointee, coerce unsized, dispatch from dyn, future, async fn, pin, result, error, send, iterators, and range support.
- Important modeled data structures include `IntoIterator`, `Iterator`, `Pointee`, `DynMetadata`, `Future`, `Pin<Box<_>>`, opaque associated types, parser combinator const-generic wrappers, and recursive associated type bounds.

## Control Flow
Each test creates a reduced Rust fixture and runs one of the shared helpers. Early cases check iterator-associated type selection, object metadata reconstruction, recursive trait bounds, and delayed predicate selection from where clauses. Middle cases exercise normalization, dyn coercion, projection-vs-associated-type distinction, cast error recovery, super-predicate elaboration, function coercion, coercion with errors, and const-generic parser combinators. Later cases cover double `IntoIterator`, dyn trait pointer coercions, async function traits, async-trait-style boxed futures, iterator/future joins, RPITIT-like associated futures, and nested associated type constraints.

## Dependencies
- Depends on `expect_test` and shared hir-ty helpers imported from `crate::tests`.
- Relies on the new trait solver's candidate selection, projection normalization, obligation elaboration, associated type equality, object safety metadata, async/future trait lowering, const-generic substitution, and error recovery.
- Uses only fixtures inside this listed source file, with minicore directives supplying required core abstractions.

## Integration Points
The file is included by `regression.rs` via `mod new_solver;`, but its scenarios are solver-specific. It integrates hir-ty inference with trait solving, method resolution, dyn coercions, async lowering, and opaque type handling. Several tests also protect editor features such as go-to-definition and hover by ensuring solver output is precise enough to resolve methods and associated types instead of collapsing to `{unknown}`.

## Risks
- New-solver behavior is actively sensitive to candidate priority and normalization timing; small solver changes can alter many inferred snapshots.
- Recursive predicates and super-predicate elaboration carry nontermination risk.
- Async and boxed-future cases combine opaque types, dyn coercions, lifetimes, and auto traits, so regressions can surface as either mismatches or lost precision.
- Error-tolerance tests must avoid both panics and over-accepting invalid obligations.

## Test/Build Signals
The file contains 23 `#[test]` cases. Passing it signals that the newer solver handles the recorded regression set for iterator normalization, object metadata, dyn coercion, const generics, async/future typing, projection equality, and recursive trait predicates.
