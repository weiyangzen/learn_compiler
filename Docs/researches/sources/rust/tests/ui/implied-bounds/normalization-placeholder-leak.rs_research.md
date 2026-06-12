# Research: sources/rust/tests/ui/implied-bounds/normalization-placeholder-leak.rs

## Purpose

`sources/rust/tests/ui/implied-bounds/normalization-placeholder-leak.rs` is a passing Rust compiler UI test focused on implied well-formedness and outlives bounds, especially normalization and trait/impl entailment interactions. It has 60 lines and 1722 bytes, with local coverage centered on region inference, outlives requirements, placeholder and bound-region handling, import resolution, glob import ambiguity, visibility and name lookup, well-formedness implied bounds, normalization before entailment, outlives obligations. Local comments note: Because of #109628, when we compute the implied bounds from \`Foo<X>\`,; we incorrectly get \`X: placeholder('x)\`.; Make sure we ignore these bogus bounds and not use them for anything useful.; //@ revisions: fail pass. Compiletest directives in the file: `revisions: fail pass`; `[fail] check-fail`; `[pass] check-pass`. The source has no inline `//~` diagnostics, so it is expected to compile according to its compiletest mode.

## Important APIs and Data Structures

The source declares fn: `test_lifetime`, `test_alias`, `main`; mod: `fail`, `pass`; struct: `Foo`; trait: `Trait`, `AnotherTrait`; type: `Ty`, `Ty2`. Important attributes include `cfg(fail)`. Relevant imports are `super::*`, and extern crates are none found in the source file. The test data structures are deliberately small Rust items whose signatures, bounds, modules, macros, or opaque return types expose one compiler behavior.

## Control Flow

`main` is the concrete entry point used to force type checking, name resolution, or execution of the scenario. well-formedness obligations are inferred from signatures and then tested during trait solving or assignment. Compiletest then validates either successful compilation/execution or the exact inline diagnostic expectations in this same source file.

## Dependencies

The test depends on imports `super::*`; compiletest configuration `revisions: fail pass`. The report intentionally does not rely on unlisted neighboring `.stderr`, `.fixed`, or harness files.

## Integration Points

This file integrates with Rust's `tests/ui` compiletest suite at its source path. Its inline attributes and `//@` directives select revisions, editions, feature gates, auxiliary crates, compile flags, or pass/fail behavior. Compiler areas touched by the test include region inference, outlives requirements, placeholder and bound-region handling, import resolution, glob import ambiguity, visibility and name lookup, well-formedness implied bounds, normalization before entailment, outlives obligations, and any named items above are the concrete hooks that force those compiler paths to run.

## Risks

the main risk is a silent regression from a pass test turning into an unexpected type-checking, resolution, or borrow-checking failure small changes in prelude, glob precedence, or macro namespace rules can alter the ambiguity outcome normalization or implied-bound shortcuts can accidentally accept unsound obligations or reject established code Because this is a minimized UI test, removing apparently unused items, comments that explain the issue, or expected-error annotations can erase the regression signal.

## Test and Build Signals

Primary signal: run the Rust UI test for `sources/rust/tests/ui/implied-bounds/normalization-placeholder-leak.rs` through compiletest, for example with `./x.py test tests/ui/implied-bounds/normalization-placeholder-leak.rs --stage 1` from a Rust checkout. Expected result is derived from the in-file directives: Compiletest directives in the file: `revisions: fail pass`; `[fail] check-fail`; `[pass] check-pass`. The source has no inline `//~` diagnostics, so it is expected to compile according to its compiletest mode. A good update keeps the source minimized while preserving those pass/fail and diagnostic signals.
