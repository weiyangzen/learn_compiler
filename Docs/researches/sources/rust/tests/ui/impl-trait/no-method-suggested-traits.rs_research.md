# Research: sources/rust/tests/ui/impl-trait/no-method-suggested-traits.rs

## Purpose

`sources/rust/tests/ui/impl-trait/no-method-suggested-traits.rs` is a diagnostic/regression Rust compiler UI test focused on general `impl Trait` behavior covering opaque type inference, lifetime capture, trait solving, coercions, and diagnostics. It has 80 lines and 2428 bytes, with local coverage centered on impl Trait, opaque return types, return-position opaque inference, region inference, outlives requirements, placeholder and bound-region handling, import resolution, glob import ambiguity, visibility and name lookup. Local comments note: test the values themselves, and autoderef.; should have no help:. Compiletest directives in the file: `edition:2015`; `aux-build:no_method_suggested_traits.rs`; `dont-require-annotations: HELP`. Inline diagnostic annotations expect 24 error, 2 help; representative messages include `no method named`; `items from traits can only be used if the trait is in scope`; `no method named \`method\` found for struct`.

## Important APIs and Data Structures

The source declares enum: `Bar`; fn: `method`, `method2`, `main`; impl: `Bar`; mod: `foo`; struct: `Foo`; trait: `Bar`. Important attributes include none found in the source file. Relevant imports are none found in the source file, and extern crates are `no_method_suggested_traits`. The test data structures are deliberately small Rust items whose signatures, bounds, modules, macros, or opaque return types expose one compiler behavior.

## Control Flow

`main` is the concrete entry point used to force type checking, name resolution, or execution of the scenario. the type checker lowers opaque `impl Trait` positions, gathers obligations, and compares inferred hidden types against declared bounds. the flow is expected to stop at the annotated diagnostics rather than producing an unannotated compiler failure. Compiletest then validates either successful compilation/execution or the exact inline diagnostic expectations in this same source file.

## Dependencies

The test depends on extern crates `no_method_suggested_traits`; compiletest configuration `edition:2015`, `aux-build:no_method_suggested_traits.rs`. The report intentionally does not rely on unlisted neighboring `.stderr`, `.fixed`, or harness files.

## Integration Points

This file integrates with Rust's `tests/ui` compiletest suite at its source path. Its inline attributes and `//@` directives select revisions, editions, feature gates, auxiliary crates, compile flags, or pass/fail behavior. Compiler areas touched by the test include impl Trait, opaque return types, return-position opaque inference, region inference, outlives requirements, placeholder and bound-region handling, import resolution, glob import ambiguity, visibility and name lookup, and any named items above are the concrete hooks that force those compiler paths to run.

## Risks

diagnostic wording and span placement are part of the intended signal, so compiler changes can require synchronized annotation updates edition-specific capture or name-resolution rules must remain explicit small changes in prelude, glob precedence, or macro namespace rules can alter the ambiguity outcome Because this is a minimized UI test, removing apparently unused items, comments that explain the issue, or expected-error annotations can erase the regression signal.

## Test and Build Signals

Primary signal: run the Rust UI test for `sources/rust/tests/ui/impl-trait/no-method-suggested-traits.rs` through compiletest, for example with `./x.py test tests/ui/impl-trait/no-method-suggested-traits.rs --stage 1` from a Rust checkout. Expected result is derived from the in-file directives: Compiletest directives in the file: `edition:2015`; `aux-build:no_method_suggested_traits.rs`; `dont-require-annotations: HELP`. Inline diagnostic annotations expect 24 error, 2 help; representative messages include `no method named`; `items from traits can only be used if the trait is in scope`; `no method named \`method\` found for struct`. A good update keeps the source minimized while preserving those pass/fail and diagnostic signals.
