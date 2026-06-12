# Research: sources/rust/tests/ui/impl-trait/rpit/precise-capture-155151.rs

## Purpose

`sources/rust/tests/ui/impl-trait/rpit/precise-capture-155151.rs` is a passing Rust compiler UI test focused on return-position `impl Trait` capture, defining-use, and lifetime inheritance behavior. It has 24 lines and 615 bytes, with local coverage centered on impl Trait, opaque return types, return-position opaque inference, region inference, outlives requirements, placeholder and bound-region handling. Local comments note: \`foo\` has an opaque type, but this function knows that it's \`Foo\`.; \`x\` should have been captured, but under old-solver the compiler; thinks it's uninitialized here.. Compiletest directives in the file: `revisions: current next`; `edition: 2021`; `[current] known-bug: #155151`; `[current] check-fail`; `[next] compile-flags: -Znext-solver`; `[next] check-pass`. The source has no inline `//~` diagnostics, so it is expected to compile according to its compiletest mode.

## Important APIs and Data Structures

The source declares fn: `wut`; struct: `Foo`. Important attributes include `crate_type = "rlib"`. Relevant imports are none found in the source file, and extern crates are none found in the source file. The test data structures are deliberately small Rust items whose signatures, bounds, modules, macros, or opaque return types expose one compiler behavior.

## Control Flow

the named functions `wut` are type-checked even when the test has no meaningful runtime path. the type checker lowers opaque `impl Trait` positions, gathers obligations, and compares inferred hidden types against declared bounds. Compiletest then validates either successful compilation/execution or the exact inline diagnostic expectations in this same source file.

## Dependencies

The test depends on compiletest configuration `revisions: current next`, `edition: 2021`, `[next] compile-flags: -Znext-solver`. The report intentionally does not rely on unlisted neighboring `.stderr`, `.fixed`, or harness files.

## Integration Points

This file integrates with Rust's `tests/ui` compiletest suite at its source path. Its inline attributes and `//@` directives select revisions, editions, feature gates, auxiliary crates, compile flags, or pass/fail behavior. Compiler areas touched by the test include impl Trait, opaque return types, return-position opaque inference, region inference, outlives requirements, placeholder and bound-region handling, and any named items above are the concrete hooks that force those compiler paths to run.

## Risks

the main risk is a silent regression from a pass test turning into an unexpected type-checking, resolution, or borrow-checking failure next-solver revisions can diverge from the current solver and make obligation ordering visible edition-specific capture or name-resolution rules must remain explicit Because this is a minimized UI test, removing apparently unused items, comments that explain the issue, or expected-error annotations can erase the regression signal.

## Test and Build Signals

Primary signal: run the Rust UI test for `sources/rust/tests/ui/impl-trait/rpit/precise-capture-155151.rs` through compiletest, for example with `./x.py test tests/ui/impl-trait/rpit/precise-capture-155151.rs --stage 1` from a Rust checkout. Expected result is derived from the in-file directives: Compiletest directives in the file: `revisions: current next`; `edition: 2021`; `[current] known-bug: #155151`; `[current] check-fail`; `[next] compile-flags: -Znext-solver`; `[next] check-pass`. The source has no inline `//~` diagnostics, so it is expected to compile according to its compiletest mode. A good update keeps the source minimized while preserving those pass/fail and diagnostic signals.
