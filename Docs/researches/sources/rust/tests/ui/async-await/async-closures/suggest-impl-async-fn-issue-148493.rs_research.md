# Research: sources/rust/tests/ui/async-await/async-closures/suggest-impl-async-fn-issue-148493.rs

## Purpose
This Rust UI test exercises async closure lowering, call trait inference, and borrow checking in `sources/rust/tests/ui/async-await/async-closures/suggest-impl-async-fn-issue-148493.rs`. It is a compile-fail or diagnostic-focused test whose source encodes the expected compiler behavior through inline annotations and crate directives. The filename ties it to regression coverage for Rust issue 148493.

## Important APIs and Data Structures
- Functions: `test1`, `test2`, `test3`, `test4`, `test5`, `test6`, `test7`, `main`

## Control Flow
- The test includes `main`, so the compiler checks a complete crate entry point even when no meaningful runtime path is expected.
- Async constructs are lowered to futures/coroutines, then checked for captures, lifetimes, sendness, drop behavior, or diagnostic quality depending on the surrounding code.
- The intended control flow is primarily compile-time: annotated expressions or item definitions are expected to trigger specific diagnostics rather than execute successfully.

## Dependencies
- Crate attributes: `#![allow(dead_code)]`

## Integration Points
- Sits in the Rust compiler UI suite as coverage for async closure lowering, call trait inference, and borrow checking.
- Harness directives shape compilation: `//@ run-rustfix`; `//@ edition: 2021`
- Relevant language/compiler subsystems: async/await syntax, async closures, associated type bindings, impl Trait, drop/destructor behavior, borrow checker interactions, edition/feature gates.

## Risks
- Async lowering changes can shift inferred generator state, capture modes, drop order, or the spans attached to diagnostics.
- Borrow checking and trait inference regressions may appear as changed errors even when the source has no runtime behavior.
- Expected diagnostics are part of the test contract; changing messages or spans may require deliberate test updates.

## Test and Build Signals
- Inline diagnostic annotations include 7 `ERROR` annotations, 7 `HELP` annotations.
- Compile directives present: `//@ run-rustfix`; `//@ edition: 2021`
- Feature/attribute gates in source: `#![allow(dead_code)]`
- The file is expected to fail or warn with diagnostics matching the inline annotations.

## Source Cues
- line 8: `//~^ ERROR the placeholder `_` is not allowed within types on item signatures for return types`
- line 5: `// The suggestion should be `impl AsyncFn()` instead of something like `{async closure@...}``
