# Research: sources/rust/src/tools/rust-analyzer/crates/hir-ty/src/tests/regression/new_solver

## Purpose
The listed work item is `sources/rust/src/tools/rust-analyzer/crates/hir-ty/src/tests/regression/new_solver`; in the repository this source exists as `sources/rust/src/tools/rust-analyzer/crates/hir-ty/src/tests/regression/new_solver.rs`. It is a regression suite for hir-ty behavior under the newer trait solver path, covering projection normalization, predicate selection, opaque generics, unsizing/coercions, super-predicate elaboration, const generics, async/future-like code, and associated type bounds.

## Important APIs/Data Structures
- `expect_test::expect` stores expected inference snapshots.
- `check_infer`, `check_types`, and `check_no_mismatches` are the assertion helpers.
- Fixtures define local `Iterator`, `IntoIterator`, `Future`, `CoerceUnsized`, `DispatchFromDyn`, `Unsize`, `DynMetadata`, parser combinator traits, GAT-like associated types, and const-generic parser ranges.
- The central solver data under test is trait obligations, associated type projections, normalization results, opaque type captures, coercion obligations, and supertrait predicate elaboration.

## Control Flow
Each `#[test]` encodes a solver regression by constructing a small fixture, running inference or type display checks, and comparing the resulting obligations/types. Early cases cover iterator projections, dyn metadata, and eager predicate selection. Middle cases cover opaque generics, normalization, dyn coercions, malformed projections, trait solving with error types, and super-predicate cycles. Later cases cover const-generic associated behavior, `Any`/trait-object coercions, double `IntoIterator`, map lookup projections, async-style `Future` joins, and associated type bounds in `impl Trait`.

## Dependencies
- Depends on the hir-ty new solver integration, projection normalization, trait obligation elaboration, coercion/unsizing handling, const generics, and opaque type inference.
- Uses local fixture definitions to model core/std traits needed by solver scenarios.
- Integrates with the same hir-ty test helpers as the broader regression suite.

## Integration Points
This file is the new-solver counterpart to the general regression suite. It verifies that solver-specific fixes stay in place and that the new solver interacts correctly with inference, coercions, opaque types, associated type bounds, and type display.

## Risks
- Solver regressions can appear as infinite loops, over-eager predicate selection, missed normalization, or incorrect coercion acceptance.
- Error-containing fixtures intentionally exercise recovery; changing how error types participate in obligations can affect expectations.
- The source-path mismatch between the work item and the repository file means automation should map the listed report to the exact work-item heading while analyzing `new_solver.rs`.

## Test/Build Signals
The repository source contains 23 `#[test]` cases. Passing it signals that the newer trait solver path remains stable for the pinned regressions around projections, coercions, opaque types, const generics, futures, and associated type bounds.
