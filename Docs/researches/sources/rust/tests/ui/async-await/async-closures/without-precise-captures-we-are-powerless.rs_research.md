# Research: sources/rust/tests/ui/async-await/async-closures/without-precise-captures-we-are-powerless.rs

## Purpose
This Rust UI test exercises async closure lowering, call trait inference, and borrow checking in `sources/rust/tests/ui/async-await/async-closures/without-precise-captures-we-are-powerless.rs`. It is a compile-fail or diagnostic-focused test whose source encodes the expected compiler behavior through inline annotations and crate directives.

## Important APIs and Data Structures
- Structs: `S`, `T`
- Functions: `outlives`, `call_once`, `simple`, `through_field`, `through_field_and_ref`, `through_field_and_ref_move`, `through_method`, `main`
- Impl blocks: `impl T`

## Control Flow
- The test includes `main`, so the compiler checks a complete crate entry point even when no meaningful runtime path is expected.
- Async constructs are lowered to futures/coroutines, then checked for captures, lifetimes, sendness, drop behavior, or diagnostic quality depending on the surrounding code.
- The intended control flow is primarily compile-time: annotated expressions or item definitions are expected to trigger specific diagnostics rather than execute successfully.

## Dependencies
- No explicit imports or auxiliary crates are visible; the test relies on the standard Rust prelude and compiler UI harness.

## Integration Points
- Sits in the Rust compiler UI suite as coverage for async closure lowering, call trait inference, and borrow checking.
- Harness directives shape compilation: `//@ edition: 2018`
- Relevant language/compiler subsystems: async/await syntax, async closures, associated type bindings, impl Trait, borrow checker interactions, macros, edition/feature gates.

## Risks
- Async lowering changes can shift inferred generator state, capture modes, drop order, or the spans attached to diagnostics.
- Borrow checking and trait inference regressions may appear as changed errors even when the source has no runtime behavior.
- The source is explicitly guarding against an internal compiler error or hang, so non-crashing behavior is part of the contract.
- Expected diagnostics are part of the test contract; changing messages or spans may require deliberate test updates.

## Test and Build Signals
- Inline diagnostic annotations include 12 `ERROR` annotations.
- Compile directives present: `//@ edition: 2018`
- The file is expected to fail or warn with diagnostics matching the inline annotations.

## Source Cues
- line 14: `let c = async || { println!("{}", *x); }; //~ ERROR `x` does not live long enough`
- line 9: `async fn call_once(f: impl AsyncFnOnce()) {`
- line 38: `outlives::<'a>(call_once(c)); //~ ERROR explicit lifetime required in the type of `x``
- line 7: `fn outlives<'a>(_: impl Sized + 'a) {}`
- line 10: `f().await;`
