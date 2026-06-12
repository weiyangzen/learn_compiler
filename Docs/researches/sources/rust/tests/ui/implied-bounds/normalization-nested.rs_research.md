# Research: sources/rust/tests/ui/implied-bounds/normalization-nested.rs

## Purpose

`sources/rust/tests/ui/implied-bounds/normalization-nested.rs` is a passing Rust compiler UI test focused on implied well-formedness and outlives bounds, especially normalization and trait/impl entailment interactions. It has 41 lines and 860 bytes, with local coverage centered on region inference, outlives requirements, placeholder and bound-region handling, well-formedness implied bounds, normalization before entailment, outlives obligations. Local comments note: Test for normalization of projections that appear in the item bounds; (versus those that appear directly in the input types).; //@ revisions: param_ty lifetime param_ty_no_compat lifetime_no_compat. Compiletest directives in the file: `revisions: param_ty lifetime param_ty_no_compat lifetime_no_compat`; `check-pass`; `[param_ty_no_compat] compile-flags: -Zno-implied-bounds-compat`; `[lifetime_no_compat] compile-flags: -Zno-implied-bounds-compat`. The source has no inline `//~` diagnostics, so it is expected to compile according to its compiletest mode.

## Important APIs and Data Structures

The source declares fn: `test_wfcheck`, `test_borrowck`, `main`; struct: `Map`; trait: `Iter`; type: `Item`. Important attributes include `cfg(any(param_ty, param_ty_no_compat))`, `cfg(any(lifetime, lifetime_no_compat))`. Relevant imports are none found in the source file, and extern crates are none found in the source file. The test data structures are deliberately small Rust items whose signatures, bounds, modules, macros, or opaque return types expose one compiler behavior.

## Control Flow

`main` is the concrete entry point used to force type checking, name resolution, or execution of the scenario. well-formedness obligations are inferred from signatures and then tested during trait solving or assignment. Compiletest then validates either successful compilation/execution or the exact inline diagnostic expectations in this same source file.

## Dependencies

The test depends on compiletest configuration `revisions: param_ty lifetime param_ty_no_compat lifetime_no_compat`, `[param_ty_no_compat] compile-flags: -Zno-implied-bounds-compat`, `[lifetime_no_compat] compile-flags: -Zno-implied-bounds-compat`. The report intentionally does not rely on unlisted neighboring `.stderr`, `.fixed`, or harness files.

## Integration Points

This file integrates with Rust's `tests/ui` compiletest suite at its source path. Its inline attributes and `//@` directives select revisions, editions, feature gates, auxiliary crates, compile flags, or pass/fail behavior. Compiler areas touched by the test include region inference, outlives requirements, placeholder and bound-region handling, well-formedness implied bounds, normalization before entailment, outlives obligations, and any named items above are the concrete hooks that force those compiler paths to run.

## Risks

the main risk is a silent regression from a pass test turning into an unexpected type-checking, resolution, or borrow-checking failure normalization or implied-bound shortcuts can accidentally accept unsound obligations or reject established code Because this is a minimized UI test, removing apparently unused items, comments that explain the issue, or expected-error annotations can erase the regression signal.

## Test and Build Signals

Primary signal: run the Rust UI test for `sources/rust/tests/ui/implied-bounds/normalization-nested.rs` through compiletest, for example with `./x.py test tests/ui/implied-bounds/normalization-nested.rs --stage 1` from a Rust checkout. Expected result is derived from the in-file directives: Compiletest directives in the file: `revisions: param_ty lifetime param_ty_no_compat lifetime_no_compat`; `check-pass`; `[param_ty_no_compat] compile-flags: -Zno-implied-bounds-compat`; `[lifetime_no_compat] compile-flags: -Zno-implied-bounds-compat`. The source has no inline `//~` diagnostics, so it is expected to compile according to its compiletest mode. A good update keeps the source minimized while preserving those pass/fail and diagnostic signals.
