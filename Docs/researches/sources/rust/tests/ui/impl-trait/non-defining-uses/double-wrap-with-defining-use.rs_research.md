# Research: sources/rust/tests/ui/impl-trait/non-defining-uses/double-wrap-with-defining-use.rs

## Purpose

`sources/rust/tests/ui/impl-trait/non-defining-uses/double-wrap-with-defining-use.rs` is a passing Rust compiler UI test focused on non-defining uses of opaque types, avoiding accidental constraints from calls, deref, blanket impls, or projections. It has 16 lines and 590 bytes, with local coverage centered on impl Trait, opaque return types, return-position opaque inference, region inference, outlives requirements, placeholder and bound-region handling. Local comments note: Regression test for ICE from issue #140545; The error message is confusing and wrong, but that's a different problem (#139350); [current]~^ ERROR: expected generic type parameter, found \`impl Foo\` [E0792]; [current]~| ERROR: type parameter \`T\` is part of concrete type but not used in parameter list for the \`impl Trait\` type alias. Compiletest directives in the file: `revisions: current next`; `[next] compile-flags: -Znext-solver`; `ignore-compare-mode-next-solver (explicit revisions)`; `[next] check-pass`. The source has no inline `//~` diagnostics, so it is expected to compile according to its compiletest mode.

## Important APIs and Data Structures

The source declares fn: `a`, `main`; trait: `Foo`. Important attributes include none found in the source file. Relevant imports are none found in the source file, and extern crates are none found in the source file. The test data structures are deliberately small Rust items whose signatures, bounds, modules, macros, or opaque return types expose one compiler behavior.

## Control Flow

`main` is the concrete entry point used to force type checking, name resolution, or execution of the scenario. the type checker lowers opaque `impl Trait` positions, gathers obligations, and compares inferred hidden types against declared bounds. Compiletest then validates either successful compilation/execution or the exact inline diagnostic expectations in this same source file.

## Dependencies

The test depends on compiletest configuration `revisions: current next`, `[next] compile-flags: -Znext-solver`, `ignore-compare-mode-next-solver (explicit revisions)`. The report intentionally does not rely on unlisted neighboring `.stderr`, `.fixed`, or harness files.

## Integration Points

This file integrates with Rust's `tests/ui` compiletest suite at its source path. Its inline attributes and `//@` directives select revisions, editions, feature gates, auxiliary crates, compile flags, or pass/fail behavior. Compiler areas touched by the test include impl Trait, opaque return types, return-position opaque inference, region inference, outlives requirements, placeholder and bound-region handling, and any named items above are the concrete hooks that force those compiler paths to run.

## Risks

the main risk is a silent regression from a pass test turning into an unexpected type-checking, resolution, or borrow-checking failure next-solver revisions can diverge from the current solver and make obligation ordering visible Because this is a minimized UI test, removing apparently unused items, comments that explain the issue, or expected-error annotations can erase the regression signal.

## Test and Build Signals

Primary signal: run the Rust UI test for `sources/rust/tests/ui/impl-trait/non-defining-uses/double-wrap-with-defining-use.rs` through compiletest, for example with `./x.py test tests/ui/impl-trait/non-defining-uses/double-wrap-with-defining-use.rs --stage 1` from a Rust checkout. Expected result is derived from the in-file directives: Compiletest directives in the file: `revisions: current next`; `[next] compile-flags: -Znext-solver`; `ignore-compare-mode-next-solver (explicit revisions)`; `[next] check-pass`. The source has no inline `//~` diagnostics, so it is expected to compile according to its compiletest mode. A good update keeps the source minimized while preserving those pass/fail and diagnostic signals.
