# Research: sources/rust/tests/ui/impl-trait/issues/type-error-post-normalization-test.rs

## Purpose

`sources/rust/tests/ui/impl-trait/issues/type-error-post-normalization-test.rs` is a diagnostic/regression Rust compiler UI test focused on regression coverage for opaque types, return-position `impl Trait`, type-alias `impl Trait`, and issue-specific inference failures. It has 24 lines and 548 bytes, with local coverage centered on impl Trait, opaque return types, return-position opaque inference, type-alias impl Trait, opaque alias definitions, defining-use checks, import resolution, glob import ambiguity, visibility and name lookup. Local comments note: This previously introduced a \`{type_error}\`\` in the MIR body; during the \`PostAnalysisNormalize\` pass. While the underlying issue; #135528 did not get fixed, this reproducer no longer ICEs.. Compiletest directives in the file: `compile-flags: -Zvalidate-mir -Zinline-mir=yes`. Inline diagnostic annotations expect 1 error; representative messages include `concrete type differs from previous defining opaque type use`.

## Important APIs and Data Structures

The source declares fn: `set`, `d`, `other_define`, `main`; type: `Tait`. Important attributes include `feature(type_alias_impl_trait)`, `define_opaque(Tait)`. Relevant imports are none found in the source file, and extern crates are none found in the source file. The test data structures are deliberately small Rust items whose signatures, bounds, modules, macros, or opaque return types expose one compiler behavior.

## Control Flow

`main` is the concrete entry point used to force type checking, name resolution, or execution of the scenario. the type checker lowers opaque `impl Trait` positions, gathers obligations, and compares inferred hidden types against declared bounds. the flow is expected to stop at the annotated diagnostics rather than producing an unannotated compiler failure. Compiletest then validates either successful compilation/execution or the exact inline diagnostic expectations in this same source file.

## Dependencies

The test depends on compiletest configuration `compile-flags: -Zvalidate-mir -Zinline-mir=yes`; unstable feature gates `feature(type_alias_impl_trait)`. The report intentionally does not rely on unlisted neighboring `.stderr`, `.fixed`, or harness files.

## Integration Points

This file integrates with Rust's `tests/ui` compiletest suite at its source path. Its inline attributes and `//@` directives select revisions, editions, feature gates, auxiliary crates, compile flags, or pass/fail behavior. Compiler areas touched by the test include impl Trait, opaque return types, return-position opaque inference, type-alias impl Trait, opaque alias definitions, defining-use checks, import resolution, glob import ambiguity, visibility and name lookup, and any named items above are the concrete hooks that force those compiler paths to run.

## Risks

diagnostic wording and span placement are part of the intended signal, so compiler changes can require synchronized annotation updates small changes in prelude, glob precedence, or macro namespace rules can alter the ambiguity outcome Because this is a minimized UI test, removing apparently unused items, comments that explain the issue, or expected-error annotations can erase the regression signal.

## Test and Build Signals

Primary signal: run the Rust UI test for `sources/rust/tests/ui/impl-trait/issues/type-error-post-normalization-test.rs` through compiletest, for example with `./x.py test tests/ui/impl-trait/issues/type-error-post-normalization-test.rs --stage 1` from a Rust checkout. Expected result is derived from the in-file directives: Compiletest directives in the file: `compile-flags: -Zvalidate-mir -Zinline-mir=yes`. Inline diagnostic annotations expect 1 error; representative messages include `concrete type differs from previous defining opaque type use`. A good update keeps the source minimized while preserving those pass/fail and diagnostic signals.
