# Research: sources/rust/tests/ui/impl-trait/non-defining-uses/call-expr-incorrect-choice-diagnostics.rs

## Purpose

`sources/rust/tests/ui/impl-trait/non-defining-uses/call-expr-incorrect-choice-diagnostics.rs` is a diagnostic/regression Rust compiler UI test focused on non-defining uses of opaque types, avoiding accidental constraints from calls, deref, blanket impls, or projections. It has 52 lines and 1277 bytes, with local coverage centered on impl Trait, opaque return types, return-position opaque inference, region inference, outlives requirements, placeholder and bound-region handling, import resolution, glob import ambiguity, visibility and name lookup. Local comments note: Testing the errors in case we've made a wrong choice when; calling an opaque.; [current]~^ ERROR expected function, found \`impl Sized\`; [next]~^^ ERROR expected function, found \`_\`. Compiletest directives in the file: `revisions: current next`; `[next] compile-flags: -Znext-solver`; `ignore-compare-mode-next-solver (explicit revisions)`. Inline diagnostic annotations expect 1 error; representative messages include `use of moved value: \`var\``.

## Important APIs and Data Structures

The source declares fn: `item_bound_is_too_weak`, `opaque_type_no_impl_fn`, `opaque_type_no_impl_fn_incorrect`, `opaque_type_deref_no_impl_fn`, `main`. Important attributes include none found in the source file. Relevant imports are `std::ops::Deref`, and extern crates are none found in the source file. The test data structures are deliberately small Rust items whose signatures, bounds, modules, macros, or opaque return types expose one compiler behavior.

## Control Flow

`main` is the concrete entry point used to force type checking, name resolution, or execution of the scenario. the type checker lowers opaque `impl Trait` positions, gathers obligations, and compares inferred hidden types against declared bounds. the flow is expected to stop at the annotated diagnostics rather than producing an unannotated compiler failure. Compiletest then validates either successful compilation/execution or the exact inline diagnostic expectations in this same source file.

## Dependencies

The test depends on imports `std::ops::Deref`; compiletest configuration `revisions: current next`, `[next] compile-flags: -Znext-solver`, `ignore-compare-mode-next-solver (explicit revisions)`. The report intentionally does not rely on unlisted neighboring `.stderr`, `.fixed`, or harness files.

## Integration Points

This file integrates with Rust's `tests/ui` compiletest suite at its source path. Its inline attributes and `//@` directives select revisions, editions, feature gates, auxiliary crates, compile flags, or pass/fail behavior. Compiler areas touched by the test include impl Trait, opaque return types, return-position opaque inference, region inference, outlives requirements, placeholder and bound-region handling, import resolution, glob import ambiguity, visibility and name lookup, and any named items above are the concrete hooks that force those compiler paths to run.

## Risks

diagnostic wording and span placement are part of the intended signal, so compiler changes can require synchronized annotation updates next-solver revisions can diverge from the current solver and make obligation ordering visible small changes in prelude, glob precedence, or macro namespace rules can alter the ambiguity outcome Because this is a minimized UI test, removing apparently unused items, comments that explain the issue, or expected-error annotations can erase the regression signal.

## Test and Build Signals

Primary signal: run the Rust UI test for `sources/rust/tests/ui/impl-trait/non-defining-uses/call-expr-incorrect-choice-diagnostics.rs` through compiletest, for example with `./x.py test tests/ui/impl-trait/non-defining-uses/call-expr-incorrect-choice-diagnostics.rs --stage 1` from a Rust checkout. Expected result is derived from the in-file directives: Compiletest directives in the file: `revisions: current next`; `[next] compile-flags: -Znext-solver`; `ignore-compare-mode-next-solver (explicit revisions)`. Inline diagnostic annotations expect 1 error; representative messages include `use of moved value: \`var\``. A good update keeps the source minimized while preserving those pass/fail and diagnostic signals.
