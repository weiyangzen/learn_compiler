# Research: sources/rust/tests/ui/impl-trait/precise-capturing/illegal-positions.rs

## Purpose

`sources/rust/tests/ui/impl-trait/precise-capturing/illegal-positions.rs` is a passing Rust compiler UI test focused on precise `use<...>` capture syntax for `impl Trait`, including editions, diagnostics, and RPITIT interactions. It has 25 lines and 908 bytes, with local coverage centered on impl Trait, opaque return types, return-position opaque inference, import resolution, glob import ambiguity, visibility and name lookup, dyn compatibility, object-safety checks, trait object projection. Local comments note: [real]~^ ERROR \`use<...>\` precise capturing syntax not allowed; [real]~| ERROR \`use<...>\` precise capturing syntax not allowed. Compiletest directives in the file: `revisions: real pre_expansion`; `[pre_expansion] check-pass`; `edition: 2021`. The source has no inline `//~` diagnostics, so it is expected to compile according to its compiletest mode.

## Important APIs and Data Structures

The source declares fn: `fun`, `dynamic`, `main`; trait: `Foo`; type: `Assoc`. Important attributes include `cfg(real)`. Relevant imports are none found in the source file, and extern crates are none found in the source file. The test data structures are deliberately small Rust items whose signatures, bounds, modules, macros, or opaque return types expose one compiler behavior.

## Control Flow

`main` is the concrete entry point used to force type checking, name resolution, or execution of the scenario. the type checker lowers opaque `impl Trait` positions, gathers obligations, and compares inferred hidden types against declared bounds. Compiletest then validates either successful compilation/execution or the exact inline diagnostic expectations in this same source file.

## Dependencies

The test depends on compiletest configuration `revisions: real pre_expansion`, `edition: 2021`. The report intentionally does not rely on unlisted neighboring `.stderr`, `.fixed`, or harness files.

## Integration Points

This file integrates with Rust's `tests/ui` compiletest suite at its source path. Its inline attributes and `//@` directives select revisions, editions, feature gates, auxiliary crates, compile flags, or pass/fail behavior. Compiler areas touched by the test include impl Trait, opaque return types, return-position opaque inference, import resolution, glob import ambiguity, visibility and name lookup, dyn compatibility, object-safety checks, trait object projection, and any named items above are the concrete hooks that force those compiler paths to run.

## Risks

the main risk is a silent regression from a pass test turning into an unexpected type-checking, resolution, or borrow-checking failure edition-specific capture or name-resolution rules must remain explicit small changes in prelude, glob precedence, or macro namespace rules can alter the ambiguity outcome Because this is a minimized UI test, removing apparently unused items, comments that explain the issue, or expected-error annotations can erase the regression signal.

## Test and Build Signals

Primary signal: run the Rust UI test for `sources/rust/tests/ui/impl-trait/precise-capturing/illegal-positions.rs` through compiletest, for example with `./x.py test tests/ui/impl-trait/precise-capturing/illegal-positions.rs --stage 1` from a Rust checkout. Expected result is derived from the in-file directives: Compiletest directives in the file: `revisions: real pre_expansion`; `[pre_expansion] check-pass`; `edition: 2021`. The source has no inline `//~` diagnostics, so it is expected to compile according to its compiletest mode. A good update keeps the source minimized while preserving those pass/fail and diagnostic signals.
