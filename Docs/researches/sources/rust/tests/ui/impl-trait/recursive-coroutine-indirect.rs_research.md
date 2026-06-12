# Research: sources/rust/tests/ui/impl-trait/recursive-coroutine-indirect.rs

## Purpose

`sources/rust/tests/ui/impl-trait/recursive-coroutine-indirect.rs` is a diagnostic/regression Rust compiler UI test focused on general `impl Trait` behavior covering opaque type inference, lifetime capture, trait solving, coercions, and diagnostics. It has 15 lines and 380 bytes, with local coverage centered on impl Trait, opaque return types, return-position opaque inference. Compiletest directives in the file: `revisions: current next`; `ignore-compare-mode-next-solver (explicit revisions)`; `[next] compile-flags: -Znext-solver`. Inline diagnostic annotations expect 1 error; representative messages include `recursion in a coroutine requires boxing`.

## Important APIs and Data Structures

The source declares fn: `coroutine_hold`, `main`. Important attributes include `feature(coroutines)`, `allow(unconditional_recursion)`, `coroutine`. Relevant imports are none found in the source file, and extern crates are none found in the source file. The test data structures are deliberately small Rust items whose signatures, bounds, modules, macros, or opaque return types expose one compiler behavior.

## Control Flow

`main` is the concrete entry point used to force type checking, name resolution, or execution of the scenario. the type checker lowers opaque `impl Trait` positions, gathers obligations, and compares inferred hidden types against declared bounds. the flow is expected to stop at the annotated diagnostics rather than producing an unannotated compiler failure. Compiletest then validates either successful compilation/execution or the exact inline diagnostic expectations in this same source file.

## Dependencies

The test depends on compiletest configuration `revisions: current next`, `ignore-compare-mode-next-solver (explicit revisions)`, `[next] compile-flags: -Znext-solver`; unstable feature gates `feature(coroutines)`. The report intentionally does not rely on unlisted neighboring `.stderr`, `.fixed`, or harness files.

## Integration Points

This file integrates with Rust's `tests/ui` compiletest suite at its source path. Its inline attributes and `//@` directives select revisions, editions, feature gates, auxiliary crates, compile flags, or pass/fail behavior. Compiler areas touched by the test include impl Trait, opaque return types, return-position opaque inference, and any named items above are the concrete hooks that force those compiler paths to run.

## Risks

diagnostic wording and span placement are part of the intended signal, so compiler changes can require synchronized annotation updates next-solver revisions can diverge from the current solver and make obligation ordering visible Because this is a minimized UI test, removing apparently unused items, comments that explain the issue, or expected-error annotations can erase the regression signal.

## Test and Build Signals

Primary signal: run the Rust UI test for `sources/rust/tests/ui/impl-trait/recursive-coroutine-indirect.rs` through compiletest, for example with `./x.py test tests/ui/impl-trait/recursive-coroutine-indirect.rs --stage 1` from a Rust checkout. Expected result is derived from the in-file directives: Compiletest directives in the file: `revisions: current next`; `ignore-compare-mode-next-solver (explicit revisions)`; `[next] compile-flags: -Znext-solver`. Inline diagnostic annotations expect 1 error; representative messages include `recursion in a coroutine requires boxing`. A good update keeps the source minimized while preserving those pass/fail and diagnostic signals.
