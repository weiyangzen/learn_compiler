# Research: sources/rust/tests/ui/async-await/async-fn/edition-2015-not-async-bound.rs

## Purpose
This Rust UI test exercises async function lowering, signature checking, and diagnostics in `sources/rust/tests/ui/async-await/async-fn/edition-2015-not-async-bound.rs`. It is a compile-pass test whose source encodes the expected compiler behavior through inline annotations and crate directives.

## Important APIs and Data Structures
- Traits: `Foo`
- Functions: `test`, `main`

## Control Flow
- The test includes `main`, so the compiler checks a complete crate entry point even when no meaningful runtime path is expected.
- Async constructs are lowered to futures/coroutines, then checked for captures, lifetimes, sendness, drop behavior, or diagnostic quality depending on the surrounding code.
- Trait declarations, impl headers, and associated type projections create obligations that drive selection, normalization, and well-formedness checking.
- The intended path is successful compilation; any new diagnostic or internal compiler error would be a regression signal.

## Dependencies
- No explicit imports or auxiliary crates are visible; the test relies on the standard Rust prelude and compiler UI harness.

## Integration Points
- Sits in the Rust compiler UI suite as coverage for async function lowering, signature checking, and diagnostics.
- Harness directives shape compilation: `//@ edition:2015`; `//@ check-pass`
- Relevant language/compiler subsystems: async/await syntax, impl Trait, edition/feature gates.

## Risks
- Async lowering changes can shift inferred generator state, capture modes, drop order, or the spans attached to diagnostics.
- Borrow checking and trait inference regressions may appear as changed errors even when the source has no runtime behavior.

## Test and Build Signals
- No inline `//~` diagnostic annotations were found in the source.
- Compile directives present: `//@ edition:2015`; `//@ check-pass`
- The file is expected to compile successfully without running meaningful runtime assertions.

## Source Cues
- line 3: `// Make sure that we don't eagerly recover `async ::Bound` in edition 2015.`
- line 9: `fn test(x: impl async ::Foo) {}`
