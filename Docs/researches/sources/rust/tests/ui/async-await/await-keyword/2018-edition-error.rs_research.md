# Research: sources/rust/tests/ui/async-await/await-keyword/2018-edition-error.rs

## Purpose
This Rust UI test exercises await keyword parsing across editions and macro contexts in `sources/rust/tests/ui/async-await/await-keyword/2018-edition-error.rs`. It is a compile-fail or diagnostic-focused test whose source encodes the expected compiler behavior through inline annotations and crate directives.

## Important APIs and Data Structures
- Structs: `await`
- Functions: `main`
- Macros: `await`

## Control Flow
- The test includes `main`, so the compiler checks a complete crate entry point even when no meaningful runtime path is expected.
- The intended control flow is primarily compile-time: annotated expressions or item definitions are expected to trigger specific diagnostics rather than execute successfully.

## Dependencies
- Imports: `use self::outer_mod::await::await;`
- Crate attributes: `#![allow(non_camel_case_types)]`

## Integration Points
- Sits in the Rust compiler UI suite as coverage for await keyword parsing across editions and macro contexts.
- Harness directives shape compilation: `//@ edition:2018`
- Relevant language/compiler subsystems: associated type bindings, macros, edition/feature gates.

## Risks
- Async lowering changes can shift inferred generator state, capture modes, drop order, or the spans attached to diagnostics.
- Borrow checking and trait inference regressions may appear as changed errors even when the source has no runtime behavior.
- Expected diagnostics are part of the test contract; changing messages or spans may require deliberate test updates.

## Test and Build Signals
- Inline diagnostic annotations include 6 `ERROR` annotations.
- Compile directives present: `//@ edition:2018`
- Feature/attribute gates in source: `#![allow(non_camel_case_types)]`
- The file is expected to fail or warn with diagnostics matching the inline annotations.

## Source Cues
- line 5: `pub mod await { //~ ERROR expected identifier`
