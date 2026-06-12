# Research: sources/rust/tests/ui/impl-trait/variance.rs

## Purpose

`sources/rust/tests/ui/impl-trait/variance.rs` is a diagnostic/regression Rust compiler UI test focused on general `impl Trait` behavior covering opaque type inference, lifetime capture, trait solving, coercions, and diagnostics. It has 23 lines and 585 bytes, with local coverage centered on impl Trait, opaque return types, return-position opaque inference, region inference, outlives requirements, placeholder and bound-region handling. Local comments note: [old]~^ ERROR ['a: *]; [e2024]~^^ ERROR ['a: *, 'a: o]; [old]~^ ERROR []; [e2024]~^^ ERROR ['a: o]. Compiletest directives in the file: `revisions: old e2024`; `[e2024] edition: 2024`. Inline diagnostic annotations expect 2 error; representative messages include `['a: *, 'a: o]`; `['a: o]`.

## Important APIs and Data Structures

The source declares fn: `not_captured_early`, `captured_early`, `not_captured_late`, `captured_late`, `main`; trait: `Captures`. Important attributes include `feature(rustc_attrs)`, `allow(internal_features)`, `rustc_dump_variances_of_opaques`. Relevant imports are none found in the source file, and extern crates are none found in the source file. The test data structures are deliberately small Rust items whose signatures, bounds, modules, macros, or opaque return types expose one compiler behavior.

## Control Flow

`main` is the concrete entry point used to force type checking, name resolution, or execution of the scenario. the type checker lowers opaque `impl Trait` positions, gathers obligations, and compares inferred hidden types against declared bounds. the flow is expected to stop at the annotated diagnostics rather than producing an unannotated compiler failure. Compiletest then validates either successful compilation/execution or the exact inline diagnostic expectations in this same source file.

## Dependencies

The test depends on compiletest configuration `revisions: old e2024`, `[e2024] edition: 2024`; unstable feature gates `feature(rustc_attrs)`. The report intentionally does not rely on unlisted neighboring `.stderr`, `.fixed`, or harness files.

## Integration Points

This file integrates with Rust's `tests/ui` compiletest suite at its source path. Its inline attributes and `//@` directives select revisions, editions, feature gates, auxiliary crates, compile flags, or pass/fail behavior. Compiler areas touched by the test include impl Trait, opaque return types, return-position opaque inference, region inference, outlives requirements, placeholder and bound-region handling, and any named items above are the concrete hooks that force those compiler paths to run.

## Risks

diagnostic wording and span placement are part of the intended signal, so compiler changes can require synchronized annotation updates edition-specific capture or name-resolution rules must remain explicit Because this is a minimized UI test, removing apparently unused items, comments that explain the issue, or expected-error annotations can erase the regression signal.

## Test and Build Signals

Primary signal: run the Rust UI test for `sources/rust/tests/ui/impl-trait/variance.rs` through compiletest, for example with `./x.py test tests/ui/impl-trait/variance.rs --stage 1` from a Rust checkout. Expected result is derived from the in-file directives: Compiletest directives in the file: `revisions: old e2024`; `[e2024] edition: 2024`. Inline diagnostic annotations expect 2 error; representative messages include `['a: *, 'a: o]`; `['a: o]`. A good update keeps the source minimized while preserving those pass/fail and diagnostic signals.
