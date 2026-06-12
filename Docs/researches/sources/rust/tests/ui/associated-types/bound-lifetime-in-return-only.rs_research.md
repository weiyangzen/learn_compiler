# Research: sources/rust/tests/ui/associated-types/bound-lifetime-in-return-only.rs
## Purpose
This file is a associated types UI test named `bound lifetime in return only`. It exercises successful compilation/execution, diagnostic output, revision-specific behavior using a compact Rust test case rather than production library code.
Source comments/directives give additional context: `[sig]~^ ERROR return type references lifetime `'a``; `[sig]~^ ERROR return type references lifetime `'a``; `[local]~^ ERROR return type references lifetime `'a``; `[structure]~^ ERROR return type references lifetime `'a``.

## Important APIs/Data Structures
- Traits: `Foo`.
- ADTs: `Struct1`, `Parameterized`.
- Functions: `sig1`, `sig2`, `local1`, `elision`, `ok1`, `ok2`, `main`.
- Associated/type aliases: `Item`, `references`, `references`, `references`, `references`.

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
- Harness directives: `@ revisions: sig local structure ok elision`, `@[ok] check-pass`.
- No inline error markers; pass/fail is determined by successful compilation or execution.

