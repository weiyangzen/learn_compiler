# Research: sources/rust/tests/ui/impl-trait/multiple-lifetimes/ordinary-bounds-pick-other.rs

## Purpose

`sources/rust/tests/ui/impl-trait/multiple-lifetimes/ordinary-bounds-pick-other.rs` is a passing Rust compiler UI test focused on multi-lifetime opaque capture selection and diagnostics for ambiguous or unsuitable region bounds. It has 42 lines and 1007 bytes, with local coverage centered on impl Trait, opaque return types, return-position opaque inference, region inference, outlives requirements, placeholder and bound-region handling. Local comments note: \`Ordinary<'a> <: Ordinary<'b>\` if \`'a: 'b\`, as with most types.; // I am purposefully avoiding the terms co- and contra-variant because; their application to regions depends on how you interpreted Rust; regions. -nikomatsakis. Compiletest directives in the file: `edition:2018`; `build-pass (FIXME(62277): could be check-pass?)`. The source has no inline `//~` diagnostics, so it is expected to compile according to its compiletest mode.

## Important APIs and Data Structures

The source declares fn: `upper_bounds`, `condition`, `main`; struct: `Ordinary`; trait: `Trait`. Important attributes include none found in the source file. Relevant imports are none found in the source file, and extern crates are none found in the source file. The test data structures are deliberately small Rust items whose signatures, bounds, modules, macros, or opaque return types expose one compiler behavior.

## Control Flow

`main` is the concrete entry point used to force type checking, name resolution, or execution of the scenario. the type checker lowers opaque `impl Trait` positions, gathers obligations, and compares inferred hidden types against declared bounds. Compiletest then validates either successful compilation/execution or the exact inline diagnostic expectations in this same source file.

## Dependencies

The test depends on compiletest configuration `edition:2018`. The report intentionally does not rely on unlisted neighboring `.stderr`, `.fixed`, or harness files.

## Integration Points

This file integrates with Rust's `tests/ui` compiletest suite at its source path. Its inline attributes and `//@` directives select revisions, editions, feature gates, auxiliary crates, compile flags, or pass/fail behavior. Compiler areas touched by the test include impl Trait, opaque return types, return-position opaque inference, region inference, outlives requirements, placeholder and bound-region handling, and any named items above are the concrete hooks that force those compiler paths to run.

## Risks

the main risk is a silent regression from a pass test turning into an unexpected type-checking, resolution, or borrow-checking failure edition-specific capture or name-resolution rules must remain explicit Because this is a minimized UI test, removing apparently unused items, comments that explain the issue, or expected-error annotations can erase the regression signal.

## Test and Build Signals

Primary signal: run the Rust UI test for `sources/rust/tests/ui/impl-trait/multiple-lifetimes/ordinary-bounds-pick-other.rs` through compiletest, for example with `./x.py test tests/ui/impl-trait/multiple-lifetimes/ordinary-bounds-pick-other.rs --stage 1` from a Rust checkout. Expected result is derived from the in-file directives: Compiletest directives in the file: `edition:2018`; `build-pass (FIXME(62277): could be check-pass?)`. The source has no inline `//~` diagnostics, so it is expected to compile according to its compiletest mode. A good update keeps the source minimized while preserving those pass/fail and diagnostic signals.
