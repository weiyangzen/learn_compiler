# Research: sources/rust/tests/ui/impl-trait/precise-capturing/external-macro.rs

## Purpose

`sources/rust/tests/ui/impl-trait/precise-capturing/external-macro.rs` is a passing Rust compiler UI test focused on precise `use<...>` capture syntax for `impl Trait`, including editions, diagnostics, and RPITIT interactions. It has 26 lines and 573 bytes, with local coverage centered on impl Trait, opaque return types, return-position opaque inference, import resolution, glob import ambiguity, visibility and name lookup, macro expansion, macro namespace resolution, generated items. Local comments note: Tests that code generated from an external macro (MBE and proc-macro) that; has an RPIT will not fail when the call-site is 2024.; https://github.com/rust-lang/rust/issues/132917. Compiletest directives in the file: `proc-macro: no-use-pm.rs`; `aux-crate: no_use_macro=no-use-macro.rs`; `edition: 2024`; `check-pass`; `ignore-backends: gcc`. The source has no inline `//~` diagnostics, so it is expected to compile according to its compiletest mode.

## Important APIs and Data Structures

The source declares fn: `main`. Important attributes include none found in the source file. Relevant imports are none found in the source file, and extern crates are none found in the source file. The test data structures are deliberately small Rust items whose signatures, bounds, modules, macros, or opaque return types expose one compiler behavior.

## Control Flow

`main` is the concrete entry point used to force type checking, name resolution, or execution of the scenario. the type checker lowers opaque `impl Trait` positions, gathers obligations, and compares inferred hidden types against declared bounds. Compiletest then validates either successful compilation/execution or the exact inline diagnostic expectations in this same source file.

## Dependencies

The test depends on compiletest configuration `edition: 2024`. The report intentionally does not rely on unlisted neighboring `.stderr`, `.fixed`, or harness files.

## Integration Points

This file integrates with Rust's `tests/ui` compiletest suite at its source path. Its inline attributes and `//@` directives select revisions, editions, feature gates, auxiliary crates, compile flags, or pass/fail behavior. Compiler areas touched by the test include impl Trait, opaque return types, return-position opaque inference, import resolution, glob import ambiguity, visibility and name lookup, macro expansion, macro namespace resolution, generated items, and any named items above are the concrete hooks that force those compiler paths to run.

## Risks

the main risk is a silent regression from a pass test turning into an unexpected type-checking, resolution, or borrow-checking failure edition-specific capture or name-resolution rules must remain explicit small changes in prelude, glob precedence, or macro namespace rules can alter the ambiguity outcome Because this is a minimized UI test, removing apparently unused items, comments that explain the issue, or expected-error annotations can erase the regression signal.

## Test and Build Signals

Primary signal: run the Rust UI test for `sources/rust/tests/ui/impl-trait/precise-capturing/external-macro.rs` through compiletest, for example with `./x.py test tests/ui/impl-trait/precise-capturing/external-macro.rs --stage 1` from a Rust checkout. Expected result is derived from the in-file directives: Compiletest directives in the file: `proc-macro: no-use-pm.rs`; `aux-crate: no_use_macro=no-use-macro.rs`; `edition: 2024`; `check-pass`; `ignore-backends: gcc`. The source has no inline `//~` diagnostics, so it is expected to compile according to its compiletest mode. A good update keeps the source minimized while preserving those pass/fail and diagnostic signals.
