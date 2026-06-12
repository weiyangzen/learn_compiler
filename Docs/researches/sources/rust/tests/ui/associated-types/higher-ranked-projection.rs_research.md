# Research: sources/rust/tests/ui/associated-types/higher-ranked-projection.rs
## Purpose
This file is a associated types UI test named `higher ranked projection`. It exercises successful compilation/execution, diagnostic output, revision-specific behavior using a compact Rust test case rather than production library code.
Source comments/directives give additional context: `[bad]~^ ERROR mismatched types`.

## Important APIs/Data Structures
- Traits: `Mirror`.
- Implementations/projections: `impl Mirror for T`.
- Functions: `foo`, `foo`, `main`.
- Associated/type aliases: `Image`, `Image`.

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
- Harness directives: `@ revisions: good bad`, `@[good] check-pass`.
- No inline error markers; pass/fail is determined by successful compilation or execution.

