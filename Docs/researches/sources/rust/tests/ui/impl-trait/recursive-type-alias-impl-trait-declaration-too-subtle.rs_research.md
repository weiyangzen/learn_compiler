# Research: sources/rust/tests/ui/impl-trait/recursive-type-alias-impl-trait-declaration-too-subtle.rs

## Purpose

`sources/rust/tests/ui/impl-trait/recursive-type-alias-impl-trait-declaration-too-subtle.rs` is a diagnostic/regression Rust compiler UI test focused on general `impl Trait` behavior covering opaque type inference, lifetime capture, trait solving, coercions, and diagnostics. It has 32 lines and 714 bytes, with local coverage centered on impl Trait, opaque return types, return-position opaque inference, type-alias impl Trait, opaque alias definitions, defining-use checks. No compiletest directives are present, so default UI-test behavior and inline diagnostics determine the expected result. Inline diagnostic annotations expect 4 error; representative messages include `: \`eq\` has an incompatible type for trait`; `: item does not constrain \`a::Foo::{opaque#0}\``; `: unconstrained opaque type`.

## Important APIs and Data Structures

The source declares fn: `eq`, `main`; impl: `PartialEq`; mod: `a`, `b`; struct: `Bar`; type: `Foo`. Important attributes include `feature(type_alias_impl_trait)`, `define_opaque(Foo)`. Relevant imports are none found in the source file, and extern crates are none found in the source file. The test data structures are deliberately small Rust items whose signatures, bounds, modules, macros, or opaque return types expose one compiler behavior.

## Control Flow

`main` is the concrete entry point used to force type checking, name resolution, or execution of the scenario. the type checker lowers opaque `impl Trait` positions, gathers obligations, and compares inferred hidden types against declared bounds. the flow is expected to stop at the annotated diagnostics rather than producing an unannotated compiler failure. Compiletest then validates either successful compilation/execution or the exact inline diagnostic expectations in this same source file.

## Dependencies

The test depends on unstable feature gates `feature(type_alias_impl_trait)`. The report intentionally does not rely on unlisted neighboring `.stderr`, `.fixed`, or harness files.

## Integration Points

This file integrates with Rust's `tests/ui` compiletest suite at its source path. Its inline attributes and `//@` directives select revisions, editions, feature gates, auxiliary crates, compile flags, or pass/fail behavior. Compiler areas touched by the test include impl Trait, opaque return types, return-position opaque inference, type-alias impl Trait, opaque alias definitions, defining-use checks, and any named items above are the concrete hooks that force those compiler paths to run.

## Risks

diagnostic wording and span placement are part of the intended signal, so compiler changes can require synchronized annotation updates Because this is a minimized UI test, removing apparently unused items, comments that explain the issue, or expected-error annotations can erase the regression signal.

## Test and Build Signals

Primary signal: run the Rust UI test for `sources/rust/tests/ui/impl-trait/recursive-type-alias-impl-trait-declaration-too-subtle.rs` through compiletest, for example with `./x.py test tests/ui/impl-trait/recursive-type-alias-impl-trait-declaration-too-subtle.rs --stage 1` from a Rust checkout. Expected result is derived from the in-file directives: No compiletest directives are present, so default UI-test behavior and inline diagnostics determine the expected result. Inline diagnostic annotations expect 4 error; representative messages include `: \`eq\` has an incompatible type for trait`; `: item does not constrain \`a::Foo::{opaque#0}\``; `: unconstrained opaque type`. A good update keeps the source minimized while preserving those pass/fail and diagnostic signals.
