# Research: sources/rust/tests/ui/impl-trait/type-alias-impl-trait-in-fn-body.rs

## Purpose

`sources/rust/tests/ui/impl-trait/type-alias-impl-trait-in-fn-body.rs` is a diagnostic/regression Rust compiler UI test focused on general `impl Trait` behavior covering opaque type inference, lifetime capture, trait solving, coercions, and diagnostics. It has 15 lines and 408 bytes, with local coverage centered on impl Trait, opaque return types, return-position opaque inference, type-alias impl Trait, opaque alias definitions, defining-use checks, import resolution, glob import ambiguity, visibility and name lookup. Local comments note: ! Test that it is basically not possible to declare *and opaquely use* opaque types; ! in function bodies. This will work again once we have a \`#[defines]\` attribute. No compiletest directives are present, so default UI-test behavior and inline diagnostics determine the expected result. Inline diagnostic annotations expect 1 error; representative messages include `: item does not constrain`.

## Important APIs and Data Structures

The source declares fn: `main`, `f`; type: `Existential`. Important attributes include `feature(type_alias_impl_trait)`, `define_opaque(Existential)`. Relevant imports are `std::fmt::Debug`, and extern crates are none found in the source file. The test data structures are deliberately small Rust items whose signatures, bounds, modules, macros, or opaque return types expose one compiler behavior.

## Control Flow

`main` is the concrete entry point used to force type checking, name resolution, or execution of the scenario. the type checker lowers opaque `impl Trait` positions, gathers obligations, and compares inferred hidden types against declared bounds. the flow is expected to stop at the annotated diagnostics rather than producing an unannotated compiler failure. Compiletest then validates either successful compilation/execution or the exact inline diagnostic expectations in this same source file.

## Dependencies

The test depends on imports `std::fmt::Debug`; unstable feature gates `feature(type_alias_impl_trait)`. The report intentionally does not rely on unlisted neighboring `.stderr`, `.fixed`, or harness files.

## Integration Points

This file integrates with Rust's `tests/ui` compiletest suite at its source path. Its inline attributes and `//@` directives select revisions, editions, feature gates, auxiliary crates, compile flags, or pass/fail behavior. Compiler areas touched by the test include impl Trait, opaque return types, return-position opaque inference, type-alias impl Trait, opaque alias definitions, defining-use checks, import resolution, glob import ambiguity, visibility and name lookup, and any named items above are the concrete hooks that force those compiler paths to run.

## Risks

diagnostic wording and span placement are part of the intended signal, so compiler changes can require synchronized annotation updates small changes in prelude, glob precedence, or macro namespace rules can alter the ambiguity outcome Because this is a minimized UI test, removing apparently unused items, comments that explain the issue, or expected-error annotations can erase the regression signal.

## Test and Build Signals

Primary signal: run the Rust UI test for `sources/rust/tests/ui/impl-trait/type-alias-impl-trait-in-fn-body.rs` through compiletest, for example with `./x.py test tests/ui/impl-trait/type-alias-impl-trait-in-fn-body.rs --stage 1` from a Rust checkout. Expected result is derived from the in-file directives: No compiletest directives are present, so default UI-test behavior and inline diagnostics determine the expected result. Inline diagnostic annotations expect 1 error; representative messages include `: item does not constrain`. A good update keeps the source minimized while preserving those pass/fail and diagnostic signals.
