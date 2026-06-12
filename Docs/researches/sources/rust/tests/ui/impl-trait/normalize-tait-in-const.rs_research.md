# Research: sources/rust/tests/ui/impl-trait/normalize-tait-in-const.rs

## Purpose

`sources/rust/tests/ui/impl-trait/normalize-tait-in-const.rs` is a diagnostic/regression Rust compiler UI test focused on general `impl Trait` behavior covering opaque type inference, lifetime capture, trait solving, coercions, and diagnostics. It has 37 lines and 697 bytes, with local coverage centered on impl Trait, opaque return types, return-position opaque inference, type-alias impl Trait, opaque alias definitions, defining-use checks, region inference, outlives requirements, placeholder and bound-region handling, import resolution, ... plus 2 more. Local comments note: ! This is a regression test for <https://github.com/rust-lang/rust/issues/103507>.. Compiletest directives in the file: `known-bug: #110395`. The source has no inline `//~` diagnostics, so it is expected to compile according to its compiletest mode.

## Important APIs and Data Structures

The source declares fn: `filter_positive`, `with_positive`, `foo`, `main`; mod: `foo`; struct: `S`; trait: `T`; type: `Item`, `Alias`. Important attributes include `feature(type_alias_impl_trait)`, `feature(const_trait_impl, const_destruct)`. Relevant imports are `std::marker::Destruct`, `foo::*`, and extern crates are none found in the source file. The test data structures are deliberately small Rust items whose signatures, bounds, modules, macros, or opaque return types expose one compiler behavior.

## Control Flow

`main` is the concrete entry point used to force type checking, name resolution, or execution of the scenario. the type checker lowers opaque `impl Trait` positions, gathers obligations, and compares inferred hidden types against declared bounds. Compiletest then validates either successful compilation/execution or the exact inline diagnostic expectations in this same source file.

## Dependencies

The test depends on imports `std::marker::Destruct`, `foo::*`; unstable feature gates `feature(type_alias_impl_trait)`, `feature(const_trait_impl, const_destruct)`. The report intentionally does not rely on unlisted neighboring `.stderr`, `.fixed`, or harness files.

## Integration Points

This file integrates with Rust's `tests/ui` compiletest suite at its source path. Its inline attributes and `//@` directives select revisions, editions, feature gates, auxiliary crates, compile flags, or pass/fail behavior. Compiler areas touched by the test include impl Trait, opaque return types, return-position opaque inference, type-alias impl Trait, opaque alias definitions, defining-use checks, region inference, outlives requirements, placeholder and bound-region handling, import resolution, ... plus 2 more, and any named items above are the concrete hooks that force those compiler paths to run.

## Risks

the main risk is a silent regression from a pass test turning into an unexpected type-checking, resolution, or borrow-checking failure small changes in prelude, glob precedence, or macro namespace rules can alter the ambiguity outcome Because this is a minimized UI test, removing apparently unused items, comments that explain the issue, or expected-error annotations can erase the regression signal.

## Test and Build Signals

Primary signal: run the Rust UI test for `sources/rust/tests/ui/impl-trait/normalize-tait-in-const.rs` through compiletest, for example with `./x.py test tests/ui/impl-trait/normalize-tait-in-const.rs --stage 1` from a Rust checkout. Expected result is derived from the in-file directives: Compiletest directives in the file: `known-bug: #110395`. The source has no inline `//~` diagnostics, so it is expected to compile according to its compiletest mode. A good update keeps the source minimized while preserving those pass/fail and diagnostic signals.
