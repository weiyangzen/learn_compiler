# Research: sources/rust/tests/ui/implied-bounds/bevy_world_query.rs

## Purpose

`sources/rust/tests/ui/implied-bounds/bevy_world_query.rs` is a passing Rust compiler UI test focused on implied well-formedness and outlives bounds, especially normalization and trait/impl entailment interactions. It has 32 lines and 822 bytes, with local coverage centered on region inference, outlives requirements, placeholder and bound-region handling, well-formedness implied bounds, normalization before entailment, outlives obligations. Local comments note: We currently special case bevy from erroring on incorrect implied bounds; from normalization (issue #109628).; Otherwise, we would expect this to hit that error.; \`Q: 'static\` is required because we need the TypeId of Q .... Compiletest directives in the file: `check-pass`; `revisions: current next`; `ignore-compare-mode-next-solver (explicit revisions)`; `[next] compile-flags: -Znext-solver`. The source has no inline `//~` diagnostics, so it is expected to compile according to its compiletest mode.

## Important APIs and Data Structures

The source declares fn: `handler`, `ref_handler`, `main`; impl: `WorldQuery`; struct: `Query`, `ParamSet`; trait: `WorldQuery`, `SystemParam`; type: `State`. Important attributes include `crate_name = "bevy_ecs"`. Relevant imports are none found in the source file, and extern crates are none found in the source file. The test data structures are deliberately small Rust items whose signatures, bounds, modules, macros, or opaque return types expose one compiler behavior.

## Control Flow

`main` is the concrete entry point used to force type checking, name resolution, or execution of the scenario. well-formedness obligations are inferred from signatures and then tested during trait solving or assignment. Compiletest then validates either successful compilation/execution or the exact inline diagnostic expectations in this same source file.

## Dependencies

The test depends on compiletest configuration `revisions: current next`, `ignore-compare-mode-next-solver (explicit revisions)`, `[next] compile-flags: -Znext-solver`. The report intentionally does not rely on unlisted neighboring `.stderr`, `.fixed`, or harness files.

## Integration Points

This file integrates with Rust's `tests/ui` compiletest suite at its source path. Its inline attributes and `//@` directives select revisions, editions, feature gates, auxiliary crates, compile flags, or pass/fail behavior. Compiler areas touched by the test include region inference, outlives requirements, placeholder and bound-region handling, well-formedness implied bounds, normalization before entailment, outlives obligations, and any named items above are the concrete hooks that force those compiler paths to run.

## Risks

the main risk is a silent regression from a pass test turning into an unexpected type-checking, resolution, or borrow-checking failure next-solver revisions can diverge from the current solver and make obligation ordering visible normalization or implied-bound shortcuts can accidentally accept unsound obligations or reject established code Because this is a minimized UI test, removing apparently unused items, comments that explain the issue, or expected-error annotations can erase the regression signal.

## Test and Build Signals

Primary signal: run the Rust UI test for `sources/rust/tests/ui/implied-bounds/bevy_world_query.rs` through compiletest, for example with `./x.py test tests/ui/implied-bounds/bevy_world_query.rs --stage 1` from a Rust checkout. Expected result is derived from the in-file directives: Compiletest directives in the file: `check-pass`; `revisions: current next`; `ignore-compare-mode-next-solver (explicit revisions)`; `[next] compile-flags: -Znext-solver`. The source has no inline `//~` diagnostics, so it is expected to compile according to its compiletest mode. A good update keeps the source minimized while preserving those pass/fail and diagnostic signals.
