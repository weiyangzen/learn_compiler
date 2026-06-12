# Research: sources/rust/tests/ui/impl-trait/must_outlive_least_region_or_bound.rs

## Purpose

`sources/rust/tests/ui/impl-trait/must_outlive_least_region_or_bound.rs` is a diagnostic/regression Rust compiler UI test focused on general `impl Trait` behavior covering opaque type inference, lifetime capture, trait solving, coercions, and diagnostics. It has 51 lines and 1722 bytes, with local coverage centered on impl Trait, opaque return types, return-position opaque inference, region inference, outlives requirements, placeholder and bound-region handling, import resolution, glob import ambiguity, visibility and name lookup, dyn compatibility, ... plus 2 more. Local comments note: Tests that a closure type containing 'b cannot be returned from a type where; only 'a was expected.. No compiletest directives are present, so default UI-test behavior and inline diagnostics determine the expected result. Inline diagnostic annotations expect 13 error; representative messages include `: captures lifetime that does not appear in bounds`; `lifetime may not live long enough`; `explicit lifetime required in the type of \`x\``; `: lifetime may not live long enough`; `the parameter type \`T\` may not live long enough`.

## Important APIs and Data Structures

The source declares fn: `elided`, `explicit`, `elided2`, `explicit2`, `foo`, `elided3`, `explicit3`, `... plus 7 more`; trait: `LifetimeTrait`. Important attributes include none found in the source file. Relevant imports are `std::fmt::Debug`, and extern crates are none found in the source file. The test data structures are deliberately small Rust items whose signatures, bounds, modules, macros, or opaque return types expose one compiler behavior.

## Control Flow

`main` is the concrete entry point used to force type checking, name resolution, or execution of the scenario. the type checker lowers opaque `impl Trait` positions, gathers obligations, and compares inferred hidden types against declared bounds. the flow is expected to stop at the annotated diagnostics rather than producing an unannotated compiler failure. Compiletest then validates either successful compilation/execution or the exact inline diagnostic expectations in this same source file.

## Dependencies

The test depends on imports `std::fmt::Debug`. The report intentionally does not rely on unlisted neighboring `.stderr`, `.fixed`, or harness files.

## Integration Points

This file integrates with Rust's `tests/ui` compiletest suite at its source path. Its inline attributes and `//@` directives select revisions, editions, feature gates, auxiliary crates, compile flags, or pass/fail behavior. Compiler areas touched by the test include impl Trait, opaque return types, return-position opaque inference, region inference, outlives requirements, placeholder and bound-region handling, import resolution, glob import ambiguity, visibility and name lookup, dyn compatibility, ... plus 2 more, and any named items above are the concrete hooks that force those compiler paths to run.

## Risks

diagnostic wording and span placement are part of the intended signal, so compiler changes can require synchronized annotation updates small changes in prelude, glob precedence, or macro namespace rules can alter the ambiguity outcome Because this is a minimized UI test, removing apparently unused items, comments that explain the issue, or expected-error annotations can erase the regression signal.

## Test and Build Signals

Primary signal: run the Rust UI test for `sources/rust/tests/ui/impl-trait/must_outlive_least_region_or_bound.rs` through compiletest, for example with `./x.py test tests/ui/impl-trait/must_outlive_least_region_or_bound.rs --stage 1` from a Rust checkout. Expected result is derived from the in-file directives: No compiletest directives are present, so default UI-test behavior and inline diagnostics determine the expected result. Inline diagnostic annotations expect 13 error; representative messages include `: captures lifetime that does not appear in bounds`; `lifetime may not live long enough`; `explicit lifetime required in the type of \`x\``; `: lifetime may not live long enough`; `the parameter type \`T\` may not live long enough`. A good update keeps the source minimized while preserving those pass/fail and diagnostic signals.
