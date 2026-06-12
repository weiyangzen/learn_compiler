# Research: sources/rust/tests/ui/impl-trait/precise-capturing/auxiliary/no-use-pm.rs

## Purpose

`sources/rust/tests/ui/impl-trait/precise-capturing/auxiliary/no-use-pm.rs` is a auxiliary support Rust compiler UI test focused on precise `use<...>` capture syntax for `impl Trait`, including editions, diagnostics, and RPITIT interactions. It has 24 lines and 473 bytes, with local coverage centered on impl Trait, opaque return types, return-position opaque inference, import resolution, glob import ambiguity, visibility and name lookup. Local comments note: A proc-macro in 2015 that has an RPIT without \`use<>\` that would cause a; problem with 2024 capturing rules.. No compiletest directives are present, so default UI-test behavior and inline diagnostics determine the expected result. The source has no inline `//~` diagnostics, so it is expected to compile according to its compiletest mode.

## Important APIs and Data Structures

The source declares fn: `pm_rpit`, `from_pm`. Important attributes include `proc_macro`. Relevant imports are `proc_macro::TokenStream`, and extern crates are `proc_macro`. The test data structures are deliberately small Rust items whose signatures, bounds, modules, macros, or opaque return types expose one compiler behavior.

## Control Flow

the named functions `pm_rpit`, `from_pm` are type-checked even when the test has no meaningful runtime path. the type checker lowers opaque `impl Trait` positions, gathers obligations, and compares inferred hidden types against declared bounds. Compiletest then validates either successful compilation/execution or the exact inline diagnostic expectations in this same source file.

## Dependencies

The test depends on extern crates `proc_macro`; imports `proc_macro::TokenStream`. The report intentionally does not rely on unlisted neighboring `.stderr`, `.fixed`, or harness files.

## Integration Points

This file integrates with Rust's `tests/ui` compiletest suite at its source path. Its inline attributes and `//@` directives select revisions, editions, feature gates, auxiliary crates, compile flags, or pass/fail behavior. Compiler areas touched by the test include impl Trait, opaque return types, return-position opaque inference, import resolution, glob import ambiguity, visibility and name lookup, and any named items above are the concrete hooks that force those compiler paths to run.

## Risks

the main risk is a silent regression from a pass test turning into an unexpected type-checking, resolution, or borrow-checking failure small changes in prelude, glob precedence, or macro namespace rules can alter the ambiguity outcome Because this is a minimized UI test, removing apparently unused items, comments that explain the issue, or expected-error annotations can erase the regression signal.

## Test and Build Signals

Primary signal: run the Rust UI test for `sources/rust/tests/ui/impl-trait/precise-capturing/auxiliary/no-use-pm.rs` through compiletest, for example with `./x.py test tests/ui/impl-trait/precise-capturing/auxiliary/no-use-pm.rs --stage 1` from a Rust checkout. Expected result is derived from the in-file directives: No compiletest directives are present, so default UI-test behavior and inline diagnostics determine the expected result. The source has no inline `//~` diagnostics, so it is expected to compile according to its compiletest mode. A good update keeps the source minimized while preserving those pass/fail and diagnostic signals.
