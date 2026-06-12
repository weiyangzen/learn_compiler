# Research: sources/rust/tests/ui/async-await/async-closures/fn-exception-target-features.rs

## Purpose
This Rust UI test exercises async closure lowering, call trait inference, and borrow checking in `sources/rust/tests/ui/async-await/async-closures/fn-exception-target-features.rs`. It is a compile-fail or diagnostic-focused test whose source encodes the expected compiler behavior through inline annotations and crate directives.

## Important APIs and Data Structures
- Functions: `target_feature`, `test`, `main`

## Control Flow
- The test includes `main`, so the compiler checks a complete crate entry point even when no meaningful runtime path is expected.
- The intended control flow is primarily compile-time: annotated expressions or item definitions are expected to trigger specific diagnostics rather than execute successfully.

## Dependencies
- Imports: `use std::future::Future;`, `use std::pin::Pin;`

## Integration Points
- Sits in the Rust compiler UI suite as coverage for async closure lowering, call trait inference, and borrow checking.
- Harness directives shape compilation: `//@ edition: 2021`; `//@ only-x86_64`
- Relevant language/compiler subsystems: associated type bindings, trait objects, impl Trait, pinning/futures polling, macros, edition/feature gates.

## Risks
- Async lowering changes can shift inferred generator state, capture modes, drop order, or the spans attached to diagnostics.
- Borrow checking and trait inference regressions may appear as changed errors even when the source has no runtime behavior.
- Expected diagnostics are part of the test contract; changing messages or spans may require deliberate test updates.

## Test and Build Signals
- Inline diagnostic annotations include 1 `ERROR` annotations.
- Compile directives present: `//@ edition: 2021`; `//@ only-x86_64`
- The file is expected to fail or warn with diagnostics matching the inline annotations.

## Source Cues
- line 15: `test(target_feature); //~ ERROR the trait bound`
- line 12: `fn test(f: impl AsyncFn()) {}`
