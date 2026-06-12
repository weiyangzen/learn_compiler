# Research: sources/rust/tests/ui/async-await/async-closures/not-clone-closure.rs

## Purpose
This Rust UI test exercises async closure lowering, call trait inference, and borrow checking in `sources/rust/tests/ui/async-await/async-closures/not-clone-closure.rs`. It is a compile-fail or diagnostic-focused test whose source encodes the expected compiler behavior through inline annotations and crate directives.

## Important APIs and Data Structures
- Structs: `NotClonableArg`, `NotClonableReturnType`, `NotClonableUpvar`
- Functions: `we_are_okay_with_not_clonable_signature`, `we_only_care_about_clonable_upvars`, `main`

## Control Flow
- The test includes `main`, so the compiler checks a complete crate entry point even when no meaningful runtime path is expected.
- Async constructs are lowered to futures/coroutines, then checked for captures, lifetimes, sendness, drop behavior, or diagnostic quality depending on the surrounding code.
- The intended control flow is primarily compile-time: annotated expressions or item definitions are expected to trigger specific diagnostics rather than execute successfully.

## Dependencies
- No explicit imports or auxiliary crates are visible; the test relies on the standard Rust prelude and compiler UI harness.

## Integration Points
- Sits in the Rust compiler UI suite as coverage for async closure lowering, call trait inference, and borrow checking.
- Harness directives shape compilation: `//@ edition: 2021`
- Relevant language/compiler subsystems: async/await syntax, async closures, associated type bindings, borrow checker interactions, macros, edition/feature gates.

## Risks
- Async lowering changes can shift inferred generator state, capture modes, drop order, or the spans attached to diagnostics.
- Borrow checking and trait inference regressions may appear as changed errors even when the source has no runtime behavior.
- Expected diagnostics are part of the test contract; changing messages or spans may require deliberate test updates.

## Test and Build Signals
- Inline diagnostic annotations include 1 `ERROR` annotations.
- Compile directives present: `//@ edition: 2021`
- The file is expected to fail or warn with diagnostics matching the inline annotations.

## Source Cues
- line 31: `//~^ ERROR the trait bound `NotClonableUpvar: Clone` is not satisfied`
- line 9: `let x = async |x: NotClonableArg| -> NotClonableReturnType { Default::default() };`
