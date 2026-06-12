# Research: sources/rust/tests/ui/associated-type-bounds/dedup-normalized-2-higher-ranked.rs
## Purpose
This file is a associated type bounds UI test named `dedup normalized 2 higher ranked`. It exercises successful compilation/execution, diagnostic output, revision-specific behavior using a compact Rust test case rather than production library code.
Source comments/directives give additional context: `We try to prove `for<'b> T::Rigid: Bound<'b, ?0>` and have 2 candidates from where-clauses:`; `- `for<'a> Bound<'a, String>``; `- `for<'a> Bound<'a, <T::Rigid as Elaborate>::Assoc>``; `This causes ambiguity unless we normalize the alias in the second candidate`.

## Important APIs/Data Structures
- Traits: `Bound`, `Trait`, `Elaborate`.
- Functions: `impls`, `test`, `main`.
- Associated/type aliases: `Rigid`, `Assoc`, `annotations`.

## Control Flow
- `main` is the crate entry point and drives the test by instantiating the relevant types, calling trait methods, or forcing type checking.

## Dependencies
- No nonlocal dependencies are declared beyond the Rust core/std prelude and the UI test harness.

## Integration Points
- The test is compiled in multiple named revisions, so behavior is compared across configuration variants.
- The source is expected to compile cleanly under compiletest.
- The file feeds trait solving, projection normalization, associated item lookup, and diagnostic regression coverage.

## Risks
- Trait-solver behavior around opaque types, trait objects, or higher-ranked binders is easy to regress with normalization changes.
- Const evaluation and array-length use sites can expose ordering, overflow, or unevaluated-const regressions.
- Diagnostic wording and span placement are part of the test contract and can break the UI baseline even when semantics remain correct.

## Test/Build Signals
- Harness directives: `@ revisions: current next`, `@ ignore-compare-mode-next-solver (explicit revisions)`, `@[next] compile-flags: -Znext-solver`, `@[next] check-pass`.
- No inline error markers; pass/fail is determined by successful compilation or execution.

