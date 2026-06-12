# Research: sources/rust/tests/ui/impl-trait/recursive-parent-trait-method-call.rs

## Purpose

`sources/rust/tests/ui/impl-trait/recursive-parent-trait-method-call.rs` is a passing Rust compiler UI test focused on general `impl Trait` behavior covering opaque type inference, lifetime capture, trait solving, coercions, and diagnostics. It has 42 lines and 1057 bytes, with local coverage centered on impl Trait, opaque return types, return-position opaque inference, region inference, outlives requirements, placeholder and bound-region handling, import resolution, glob import ambiguity, visibility and name lookup, dyn compatibility, ... plus 2 more. Local comments note: ! This test checks that we can resolve the \`boxed\` method call to \`FutureExt\`,; ! because we know that the anonymous future does not implement \`StreamExt\`.. Compiletest directives in the file: `edition: 2021`; `check-pass`. The source has no inline `//~` diagnostics, so it is expected to compile according to its compiletest mode.

## Important APIs and Data Structures

The source declares fn: `boxed`, `go`, `spawn`, `main`; trait: `FutureExt`, `StreamExt`. Important attributes include none found in the source file. Relevant imports are `std::future::Future`, `std::pin::Pin`, and extern crates are none found in the source file. The test data structures are deliberately small Rust items whose signatures, bounds, modules, macros, or opaque return types expose one compiler behavior.

## Control Flow

`main` is the concrete entry point used to force type checking, name resolution, or execution of the scenario. the type checker lowers opaque `impl Trait` positions, gathers obligations, and compares inferred hidden types against declared bounds. Compiletest then validates either successful compilation/execution or the exact inline diagnostic expectations in this same source file.

## Dependencies

The test depends on imports `std::future::Future`, `std::pin::Pin`; compiletest configuration `edition: 2021`. The report intentionally does not rely on unlisted neighboring `.stderr`, `.fixed`, or harness files.

## Integration Points

This file integrates with Rust's `tests/ui` compiletest suite at its source path. Its inline attributes and `//@` directives select revisions, editions, feature gates, auxiliary crates, compile flags, or pass/fail behavior. Compiler areas touched by the test include impl Trait, opaque return types, return-position opaque inference, region inference, outlives requirements, placeholder and bound-region handling, import resolution, glob import ambiguity, visibility and name lookup, dyn compatibility, ... plus 2 more, and any named items above are the concrete hooks that force those compiler paths to run.

## Risks

the main risk is a silent regression from a pass test turning into an unexpected type-checking, resolution, or borrow-checking failure edition-specific capture or name-resolution rules must remain explicit small changes in prelude, glob precedence, or macro namespace rules can alter the ambiguity outcome Because this is a minimized UI test, removing apparently unused items, comments that explain the issue, or expected-error annotations can erase the regression signal.

## Test and Build Signals

Primary signal: run the Rust UI test for `sources/rust/tests/ui/impl-trait/recursive-parent-trait-method-call.rs` through compiletest, for example with `./x.py test tests/ui/impl-trait/recursive-parent-trait-method-call.rs --stage 1` from a Rust checkout. Expected result is derived from the in-file directives: Compiletest directives in the file: `edition: 2021`; `check-pass`. The source has no inline `//~` diagnostics, so it is expected to compile according to its compiletest mode. A good update keeps the source minimized while preserving those pass/fail and diagnostic signals.
