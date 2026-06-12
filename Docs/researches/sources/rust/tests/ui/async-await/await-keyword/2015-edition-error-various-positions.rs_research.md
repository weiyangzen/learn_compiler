# Research: sources/rust/tests/ui/async-await/await-keyword/2015-edition-error-various-positions.rs

## Purpose
This Rust UI test exercises await keyword parsing across editions and macro contexts in `sources/rust/tests/ui/async-await/await-keyword/2015-edition-error-various-positions.rs`. It is a compile-fail or diagnostic-focused test whose source encodes the expected compiler behavior through inline annotations and crate directives.

## Important APIs and Data Structures
- Structs: `await`, `Foo`
- Functions: `main`
- Macros: `await`
- Impl blocks: `impl Foo`

## Control Flow
- The test includes `main`, so the compiler checks a complete crate entry point even when no meaningful runtime path is expected.
- The intended control flow is primarily compile-time: annotated expressions or item definitions are expected to trigger specific diagnostics rather than execute successfully.

## Dependencies
- Imports: `use outer_mod::await::await;`
- Crate attributes: `#![allow(non_camel_case_types)]`, `#![deny(keyword_idents)]`

## Integration Points
- Sits in the Rust compiler UI suite as coverage for await keyword parsing across editions and macro contexts.
- Harness directives shape compilation: `//@ edition:2015`
- Relevant language/compiler subsystems: associated type bindings, impl Trait, macros, edition/feature gates.

## Risks
- Async lowering changes can shift inferred generator state, capture modes, drop order, or the spans attached to diagnostics.
- Borrow checking and trait inference regressions may appear as changed errors even when the source has no runtime behavior.
- Expected diagnostics are part of the test contract; changing messages or spans may require deliberate test updates.

## Test and Build Signals
- Inline diagnostic annotations include 10 `ERROR` annotations, 10 `WARN` annotations.
- Compile directives present: `//@ edition:2015`
- Feature/attribute gates in source: `#![allow(non_camel_case_types)]`; `#![deny(keyword_idents)]`
- The file is expected to fail or warn with diagnostics matching the inline annotations.

## Source Cues
- line 6: `pub mod await { //~ ERROR `await` is a keyword in the 2018 edition`
- line 21: `impl Foo { fn await() {} }`
