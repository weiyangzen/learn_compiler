# Research: sources/rust/tests/ui/impl-trait/precise-capturing/overcaptures-2024.rs

## Purpose

`sources/rust/tests/ui/impl-trait/precise-capturing/overcaptures-2024.rs` is a diagnostic/regression Rust compiler UI test focused on precise `use<...>` capture syntax for `impl Trait`, including editions, diagnostics, and RPITIT interactions. It has 49 lines and 1703 bytes, with local coverage centered on impl Trait, opaque return types, return-position opaque inference, async trait methods, future-returning trait methods, lifetime capture in async desugaring, region inference, outlives requirements, placeholder and bound-region handling. Compiletest directives in the file: `run-rustfix`; `edition: 2018`. Inline diagnostic annotations expect 8 error, 8 warning; representative messages include `\`impl Sized\` will capture more lifetimes than possibly intended in edition 2024`; `this changes meaning in Rust 2024`; `\`impl Sized + '_\` will capture more lifetimes than possibly intended in edition 2024`; `\`impl Clone\` will capture more lifetimes than possibly intended in edition 2024`.

## Important APIs and Data Structures

The source declares fn: `named`, `implicit`, `hello`, `hrtb`, `apit`, `apit2`, `async_fn`, `... plus 2 more`; impl: `W`, `Higher`; struct: `W`; trait: `Higher`; type: `Output`. Important attributes include `allow(unused)`, `deny(impl_trait_overcaptures)`. Relevant imports are none found in the source file, and extern crates are none found in the source file. The test data structures are deliberately small Rust items whose signatures, bounds, modules, macros, or opaque return types expose one compiler behavior.

## Control Flow

`main` is the concrete entry point used to force type checking, name resolution, or execution of the scenario. the type checker lowers opaque `impl Trait` positions, gathers obligations, and compares inferred hidden types against declared bounds. the flow is expected to stop at the annotated diagnostics rather than producing an unannotated compiler failure. Compiletest then validates either successful compilation/execution or the exact inline diagnostic expectations in this same source file.

## Dependencies

The test depends on compiletest configuration `edition: 2018`. The report intentionally does not rely on unlisted neighboring `.stderr`, `.fixed`, or harness files.

## Integration Points

This file integrates with Rust's `tests/ui` compiletest suite at its source path. Its inline attributes and `//@` directives select revisions, editions, feature gates, auxiliary crates, compile flags, or pass/fail behavior. Compiler areas touched by the test include impl Trait, opaque return types, return-position opaque inference, async trait methods, future-returning trait methods, lifetime capture in async desugaring, region inference, outlives requirements, placeholder and bound-region handling, and any named items above are the concrete hooks that force those compiler paths to run.

## Risks

diagnostic wording and span placement are part of the intended signal, so compiler changes can require synchronized annotation updates edition-specific capture or name-resolution rules must remain explicit Because this is a minimized UI test, removing apparently unused items, comments that explain the issue, or expected-error annotations can erase the regression signal.

## Test and Build Signals

Primary signal: run the Rust UI test for `sources/rust/tests/ui/impl-trait/precise-capturing/overcaptures-2024.rs` through compiletest, for example with `./x.py test tests/ui/impl-trait/precise-capturing/overcaptures-2024.rs --stage 1` from a Rust checkout. Expected result is derived from the in-file directives: Compiletest directives in the file: `run-rustfix`; `edition: 2018`. Inline diagnostic annotations expect 8 error, 8 warning; representative messages include `\`impl Sized\` will capture more lifetimes than possibly intended in edition 2024`; `this changes meaning in Rust 2024`; `\`impl Sized + '_\` will capture more lifetimes than possibly intended in edition 2024`; `\`impl Clone\` will capture more lifetimes than possibly intended in edition 2024`. A good update keeps the source minimized while preserving those pass/fail and diagnostic signals.
