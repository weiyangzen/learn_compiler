# Research: sources/rust/src/tools/rust-analyzer/crates/hir-ty/src/tests/regression.rs

## Purpose
This file is a broad hir-ty regression suite for historical bugs and issue-numbered failures. It tests crash resistance, inference recovery, trait and projection behavior, const generics, closures, async/future typing, dyn coercions, macros, cfg tails, method resolution interactions, recursive types, and many edge cases that do not fit a narrower thematic test file.

## Important APIs/Data Structures
- `mod new_solver;` includes the sibling new-solver regression module.
- `check_infer` validates full inference snapshots.
- `check_types` validates selected inferred types in inline comments.
- `check_no_mismatches` asserts absence of type mismatch diagnostics.
- `check` validates inline diagnostics for targeted error cases.
- `expect!` stores snapshots for larger regressions.
- Fixtures model many Rust constructs: arrays, slices, macros, traits, associated types, impl traits, const generics, dyn traits, closures, async blocks, futures, iterators, deref, coercions, and simulated core/lang items.

## Control Flow
Each `#[test]` is independent and encodes a previous failure scenario. Early tests cover old bugs and crash cases such as enum fields, unresolved patterns, recursive variables, array expected types, and standard-library inspired crashes. Middle tests cover issue-numbered cases involving macro calls, name conflicts, `$crate`, Diesel-like where clauses, deref/lifetime interactions, cfg tails, impl trait in option-like types, nested closures, const generics, iterator chains, dyn coercions, and async-trait-like futures. Later tests cover newer regressions around associated item normalization, supertrait elaboration, coercions with errors, parser combinator const generics, double `IntoIterator`, async functions, RPITIT-like futures, recursive associated type bounds, and supertrait method resolution.

## Dependencies
- Depends on `expect_test`, `crate::tests::check`, and sibling hir-ty helpers.
- Relies on nearly every part of hir-ty: expression inference, trait solving, projection normalization, method resolution, coercion, dyn/object handling, async lowering, opaque types, const generics, macro expansion, pattern inference, and diagnostics.
- Many fixtures use `//- minicore:` directives to provide small slices of core functionality.

## Integration Points
This module is a catch-all integration safety net. It links hir-ty to macro expansion, def maps, minicore, trait solving, lowering, and type display through realistic reduced examples from bugs. The `mod new_solver;` declaration means the broader regression area also includes a separate set of tests specific to the newer trait solver behavior.

## Risks
- The suite is intentionally heterogeneous, so failures can point to many subsystems and require careful triage.
- Snapshot tests may change for harmless display improvements, while no-mismatch tests may hide reduced diagnostic quality.
- Historical bug fixtures can become stale if language support evolves, but removing them risks reintroducing crashes or hangs.
- Because many tests are minimized reproductions, they may rely on recovery behavior around unknown names or incomplete minicore definitions.

## Test/Build Signals
The file contains 106 `#[test]` cases and declares the `new_solver` submodule. Passing it signals broad regression health for hir-ty across old crashes, known issue reductions, trait/projection behavior, const generics, dyn coercions, async/future typing, and inference recovery.
