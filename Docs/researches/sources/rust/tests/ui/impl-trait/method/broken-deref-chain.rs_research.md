# Research: sources/rust/tests/ui/impl-trait/method/broken-deref-chain.rs

## Purpose

`sources/rust/tests/ui/impl-trait/method/broken-deref-chain.rs` is a passing Rust compiler UI test focused on method lookup and autoderef behavior when the receiver or return type involves `impl Trait` opaques. It has 47 lines and 1229 bytes, with local coverage centered on impl Trait, opaque return types, return-position opaque inference, import resolution, glob import ambiguity, visibility and name lookup. Local comments note: An annoying edge case of method selection. While computing the deref-chain; constrains \`T\` to \`u32\`, the final method candidate does not and instead; constrains to \`i32\`. In this case, we no longer check that the opaque; remains unconstrained. Both method calls in this test constrain the opaque. Compiletest directives in the file: `revisions: current next`; `[next] compile-flags: -Znext-solver`; `[next] check-pass`. The source has no inline `//~` diagnostics, so it is expected to compile according to its compiletest mode.

## Important APIs and Data Structures

The source declares fn: `deref`, `method`, `inherent_method`, `trait_method`, `main`; impl: `Foo`, `Trait`; struct: `Foo`; trait: `Trait`; type: `Target`. Important attributes include none found in the source file. Relevant imports are `std::ops::Deref`, and extern crates are none found in the source file. The test data structures are deliberately small Rust items whose signatures, bounds, modules, macros, or opaque return types expose one compiler behavior.

## Control Flow

`main` is the concrete entry point used to force type checking, name resolution, or execution of the scenario. the type checker lowers opaque `impl Trait` positions, gathers obligations, and compares inferred hidden types against declared bounds. Compiletest then validates either successful compilation/execution or the exact inline diagnostic expectations in this same source file.

## Dependencies

The test depends on imports `std::ops::Deref`; compiletest configuration `revisions: current next`, `[next] compile-flags: -Znext-solver`. The report intentionally does not rely on unlisted neighboring `.stderr`, `.fixed`, or harness files.

## Integration Points

This file integrates with Rust's `tests/ui` compiletest suite at its source path. Its inline attributes and `//@` directives select revisions, editions, feature gates, auxiliary crates, compile flags, or pass/fail behavior. Compiler areas touched by the test include impl Trait, opaque return types, return-position opaque inference, import resolution, glob import ambiguity, visibility and name lookup, and any named items above are the concrete hooks that force those compiler paths to run.

## Risks

the main risk is a silent regression from a pass test turning into an unexpected type-checking, resolution, or borrow-checking failure next-solver revisions can diverge from the current solver and make obligation ordering visible small changes in prelude, glob precedence, or macro namespace rules can alter the ambiguity outcome Because this is a minimized UI test, removing apparently unused items, comments that explain the issue, or expected-error annotations can erase the regression signal.

## Test and Build Signals

Primary signal: run the Rust UI test for `sources/rust/tests/ui/impl-trait/method/broken-deref-chain.rs` through compiletest, for example with `./x.py test tests/ui/impl-trait/method/broken-deref-chain.rs --stage 1` from a Rust checkout. Expected result is derived from the in-file directives: Compiletest directives in the file: `revisions: current next`; `[next] compile-flags: -Znext-solver`; `[next] check-pass`. The source has no inline `//~` diagnostics, so it is expected to compile according to its compiletest mode. A good update keeps the source minimized while preserving those pass/fail and diagnostic signals.
