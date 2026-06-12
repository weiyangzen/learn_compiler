# Research: sources/rust/tests/ui/impl-trait/in-trait/opaque-variances.rs

## Purpose

`sources/rust/tests/ui/impl-trait/in-trait/opaque-variances.rs` is a passing Rust compiler UI test focused on return-position `impl Trait` in traits (RPITIT), synthetic associated types, trait impl compatibility, and lifetime/capture rules. It has 14 lines and 453 bytes, with local coverage centered on RPITIT, return-position impl Trait in traits, synthetic associated types, impl Trait, opaque return types, return-position opaque inference, region inference, outlives requirements, placeholder and bound-region handling. Local comments note: in NLL, we want to make sure that the \`'a\` subst of \`foo\` does not get; related between \`x\` and the RHS of the assignment. That would require; that the temp is live for the lifetime of the variable \`x\`, which of; course is not necessary since \`'a\` is not captured by the RPIT.. Compiletest directives in the file: `check-pass`; `compile-flags: -Znext-solver`. The source has no inline `//~` diagnostics, so it is expected to compile according to its compiletest mode.

## Important APIs and Data Structures

The source declares fn: `foo`, `main`. Important attributes include none found in the source file. Relevant imports are none found in the source file, and extern crates are none found in the source file. The test data structures are deliberately small Rust items whose signatures, bounds, modules, macros, or opaque return types expose one compiler behavior.

## Control Flow

`main` is the concrete entry point used to force type checking, name resolution, or execution of the scenario. the type checker lowers opaque `impl Trait` positions, gathers obligations, and compares inferred hidden types against declared bounds. Compiletest then validates either successful compilation/execution or the exact inline diagnostic expectations in this same source file.

## Dependencies

The test depends on compiletest configuration `compile-flags: -Znext-solver`. The report intentionally does not rely on unlisted neighboring `.stderr`, `.fixed`, or harness files.

## Integration Points

This file integrates with Rust's `tests/ui` compiletest suite at its source path. Its inline attributes and `//@` directives select revisions, editions, feature gates, auxiliary crates, compile flags, or pass/fail behavior. Compiler areas touched by the test include RPITIT, return-position impl Trait in traits, synthetic associated types, impl Trait, opaque return types, return-position opaque inference, region inference, outlives requirements, placeholder and bound-region handling, and any named items above are the concrete hooks that force those compiler paths to run.

## Risks

the main risk is a silent regression from a pass test turning into an unexpected type-checking, resolution, or borrow-checking failure next-solver revisions can diverge from the current solver and make obligation ordering visible RPITIT lowering creates synthetic associated items whose generics and implied bounds are easy to mis-map Because this is a minimized UI test, removing apparently unused items, comments that explain the issue, or expected-error annotations can erase the regression signal.

## Test and Build Signals

Primary signal: run the Rust UI test for `sources/rust/tests/ui/impl-trait/in-trait/opaque-variances.rs` through compiletest, for example with `./x.py test tests/ui/impl-trait/in-trait/opaque-variances.rs --stage 1` from a Rust checkout. Expected result is derived from the in-file directives: Compiletest directives in the file: `check-pass`; `compile-flags: -Znext-solver`. The source has no inline `//~` diagnostics, so it is expected to compile according to its compiletest mode. A good update keeps the source minimized while preserving those pass/fail and diagnostic signals.
