# Research: sources/rust/tests/ui/async-await/await-keyword/2015-edition-warning.rs

## Purpose
This Rust UI test exercises await keyword parsing across editions and macro contexts in `sources/rust/tests/ui/async-await/await-keyword/2015-edition-warning.rs`. It is a compile-fail or diagnostic-focused test whose source encodes the expected compiler behavior through inline annotations and crate directives.

## Important APIs and Data Structures
- Structs: `await`
- Functions: `main`

## Control Flow
- The test includes `main`, so the compiler checks a complete crate entry point even when no meaningful runtime path is expected.
- The intended control flow is primarily compile-time: annotated expressions or item definitions are expected to trigger specific diagnostics rather than execute successfully.

## Dependencies
- Imports: `use outer_mod::await::await;`
- Crate attributes: `#![allow(non_camel_case_types)]`, `#![deny(keyword_idents)]`

## Integration Points
- Sits in the Rust compiler UI suite as coverage for await keyword parsing across editions and macro contexts.
- Harness directives shape compilation: `//@ edition:2015`; `//@ run-rustfix`
- Relevant language/compiler subsystems: associated type bindings, edition/feature gates.

## Risks
- Async lowering changes can shift inferred generator state, capture modes, drop order, or the spans attached to diagnostics.
- Borrow checking and trait inference regressions may appear as changed errors even when the source has no runtime behavior.
- Expected diagnostics are part of the test contract; changing messages or spans may require deliberate test updates.

## Test and Build Signals
- Inline diagnostic annotations include 6 `ERROR` annotations, 6 `WARN` annotations.
- Compile directives present: `//@ edition:2015`; `//@ run-rustfix`
- Feature/attribute gates in source: `#![allow(non_camel_case_types)]`; `#![deny(keyword_idents)]`
- The file is expected to fail or warn with diagnostics matching the inline annotations.

## Source Cues
- line 9: `//~^ ERROR `await` is a keyword`
- line 8: `pub mod await {`
