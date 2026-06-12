# Research: sources/rust/tests/ui/async-await/drop-and-assign.rs

## Purpose
This Rust UI test exercises async/await type checking, lowering, and borrow checking in `sources/rust/tests/ui/async-await/drop-and-assign.rs`. It is a compile-pass test whose source encodes the expected compiler behavior through inline annotations and crate directives.

## Important APIs and Data Structures
- Structs: `A`
- Functions: `f`, `assert_send`, `main`
- Impl blocks: `impl Drop for A`

## Control Flow
- The test includes `main`, so the compiler checks a complete crate entry point even when no meaningful runtime path is expected.
- Async constructs are lowered to futures/coroutines, then checked for captures, lifetimes, sendness, drop behavior, or diagnostic quality depending on the surrounding code.
- The intended path is successful compilation; any new diagnostic or internal compiler error would be a regression signal.

## Dependencies
- No explicit imports or auxiliary crates are visible; the test relies on the standard Rust prelude and compiler UI harness.

## Integration Points
- Sits in the Rust compiler UI suite as coverage for async/await type checking, lowering, and borrow checking.
- Harness directives shape compilation: `//@ edition:2021`; `//@ build-pass`
- Relevant language/compiler subsystems: async/await syntax, impl Trait, drop/destructor behavior, borrow checker interactions, edition/feature gates.

## Risks
- Async lowering changes can shift inferred generator state, capture modes, drop order, or the spans attached to diagnostics.
- Borrow checking and trait inference regressions may appear as changed errors even when the source has no runtime behavior.

## Test and Build Signals
- No inline `//~` diagnostic annotations were found in the source.
- Compile directives present: `//@ edition:2021`; `//@ build-pass`
- The file is expected to compile successfully without running meaningful runtime assertions.

## Source Cues
- line 7: `pub async fn f() {`
- line 5: `impl Drop for A { fn drop(&mut self) {} }`
- line 11: `async {}.await;`
