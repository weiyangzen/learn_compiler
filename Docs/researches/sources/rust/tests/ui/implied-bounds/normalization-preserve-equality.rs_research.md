# Research: sources/rust/tests/ui/implied-bounds/normalization-preserve-equality.rs

## Purpose

`sources/rust/tests/ui/implied-bounds/normalization-preserve-equality.rs` is a passing Rust compiler UI test focused on implied well-formedness and outlives bounds, especially normalization and trait/impl entailment interactions. It has 31 lines and 813 bytes, with local coverage centered on region inference, outlives requirements, placeholder and bound-region handling, well-formedness implied bounds, normalization before entailment, outlives obligations. Local comments note: All the revisions should pass. \`borrowck_current\` revision is a bug!; //@ ignore-compare-mode-next-solver (explicit revisions). Compiletest directives in the file: `ignore-compare-mode-next-solver (explicit revisions)`; `revisions: wfcheck borrowck_current borrowck_next`; `[wfcheck] check-pass`; `[borrowck_current] check-fail`; `[borrowck_current] known-bug: #106569`; `[borrowck_next] compile-flags: -Znext-solver`; `[borrowck_next] check-pass`. The source has no inline `//~` diagnostics, so it is expected to compile according to its compiletest mode.

## Important APIs and Data Structures

The source declares fn: `test_borrowck`, `main`; struct: `Equal`; trait: `Trait`, `WfCheckTrait`; type: `Ty`. Important attributes include `cfg(wfcheck)`, `cfg(any(borrowck_current, borrowck_next))`. Relevant imports are none found in the source file, and extern crates are none found in the source file. The test data structures are deliberately small Rust items whose signatures, bounds, modules, macros, or opaque return types expose one compiler behavior.

## Control Flow

`main` is the concrete entry point used to force type checking, name resolution, or execution of the scenario. well-formedness obligations are inferred from signatures and then tested during trait solving or assignment. Compiletest then validates either successful compilation/execution or the exact inline diagnostic expectations in this same source file.

## Dependencies

The test depends on compiletest configuration `ignore-compare-mode-next-solver (explicit revisions)`, `revisions: wfcheck borrowck_current borrowck_next`, `[borrowck_next] compile-flags: -Znext-solver`. The report intentionally does not rely on unlisted neighboring `.stderr`, `.fixed`, or harness files.

## Integration Points

This file integrates with Rust's `tests/ui` compiletest suite at its source path. Its inline attributes and `//@` directives select revisions, editions, feature gates, auxiliary crates, compile flags, or pass/fail behavior. Compiler areas touched by the test include region inference, outlives requirements, placeholder and bound-region handling, well-formedness implied bounds, normalization before entailment, outlives obligations, and any named items above are the concrete hooks that force those compiler paths to run.

## Risks

the main risk is a silent regression from a pass test turning into an unexpected type-checking, resolution, or borrow-checking failure next-solver revisions can diverge from the current solver and make obligation ordering visible normalization or implied-bound shortcuts can accidentally accept unsound obligations or reject established code Because this is a minimized UI test, removing apparently unused items, comments that explain the issue, or expected-error annotations can erase the regression signal.

## Test and Build Signals

Primary signal: run the Rust UI test for `sources/rust/tests/ui/implied-bounds/normalization-preserve-equality.rs` through compiletest, for example with `./x.py test tests/ui/implied-bounds/normalization-preserve-equality.rs --stage 1` from a Rust checkout. Expected result is derived from the in-file directives: Compiletest directives in the file: `ignore-compare-mode-next-solver (explicit revisions)`; `revisions: wfcheck borrowck_current borrowck_next`; `[wfcheck] check-pass`; `[borrowck_current] check-fail`; `[borrowck_current] known-bug: #106569`; `[borrowck_next] compile-flags: -Znext-solver`; `[borrowck_next] check-pass`. The source has no inline `//~` diagnostics, so it is expected to compile according to its compiletest mode. A good update keeps the source minimized while preserving those pass/fail and diagnostic signals.
