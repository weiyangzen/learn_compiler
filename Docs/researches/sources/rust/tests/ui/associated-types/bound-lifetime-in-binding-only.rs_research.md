# Research: sources/rust/tests/ui/associated-types/bound-lifetime-in-binding-only.rs
## Purpose
This file is a associated types UI test named `bound lifetime in binding only`. It exercises successful compilation/execution, diagnostic output, revision-specific behavior using a compact Rust test case rather than production library code.
Source comments/directives give additional context: `[angle]~^ ERROR binding for associated type `Item` references lifetime `'a``; `[angle]~^ ERROR binding for associated type `Item` references lifetime `'a``; `[angle]~^ ERROR binding for associated type `Item` references lifetime `'a``; `[angle]~^ ERROR binding for associated type `Item` references lifetime `'a``.

## Important APIs/Data Structures
- Traits: `Foo`.
- ADTs: `Parameterized`.
- Functions: `angle`, `angle1`, `angle2`, `angle3`, `paren`, `paren1`, `paren2`, `paren3`, `elision`, `ok1` and 3 more.
- Associated/type aliases: `Item`.

## Control Flow
- `main` is the crate entry point and drives the test by instantiating the relevant types, calling trait methods, or forcing type checking.

## Dependencies
- Requires unstable feature gates: `unboxed_closures`.

## Integration Points
- The test is compiled in multiple named revisions, so behavior is compared across configuration variants.
- The source is expected to compile cleanly under compiletest.
- The file feeds trait solving, projection normalization, associated item lookup, and diagnostic regression coverage.

## Risks
- Trait-solver behavior around opaque types, trait objects, or higher-ranked binders is easy to regress with normalization changes.
- Const evaluation and array-length use sites can expose ordering, overflow, or unevaluated-const regressions.
- Diagnostic wording and span placement are part of the test contract and can break the UI baseline even when semantics remain correct.
- Unstable feature gates mean the test may need updates when feature names, gates, or diagnostics evolve.

## Test/Build Signals
- Harness directives: `@ revisions: angle paren ok elision`, `@[ok] check-pass`.
- No inline error markers; pass/fail is determined by successful compilation or execution.

