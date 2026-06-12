# Research: sources/rust/tests/ui/impl-trait/in-trait/assumed-wf-bounds-in-impl.rs

## Purpose

`sources/rust/tests/ui/impl-trait/in-trait/assumed-wf-bounds-in-impl.rs` is a passing Rust compiler UI test focused on return-position `impl Trait` in traits (RPITIT), synthetic associated types, trait impl compatibility, and lifetime/capture rules. It has 29 lines and 588 bytes, with local coverage centered on RPITIT, return-position impl Trait in traits, synthetic associated types, impl Trait, opaque return types, return-position opaque inference, async trait methods, future-returning trait methods, lifetime capture in async desugaring, region inference, ... plus 5 more. Local comments note: issue: 113796; Checking that the synthetic \`<Self as AsyncLendingIterator>::next()\` GAT; is well-formed requires being able to assume the WF types of \`next\`.. Compiletest directives in the file: `check-pass`; `edition: 2021`. The source has no inline `//~` diagnostics, so it is expected to compile according to its compiletest mode.

## Important APIs and Data Structures

The source declares fn: `next`, `main`; struct: `Lend`; trait: `AsyncLendingIterator`; type: `Item`. Important attributes include `allow(async_fn_in_trait)`. Relevant imports are none found in the source file, and extern crates are none found in the source file. The test data structures are deliberately small Rust items whose signatures, bounds, modules, macros, or opaque return types expose one compiler behavior.

## Control Flow

`main` is the concrete entry point used to force type checking, name resolution, or execution of the scenario. the type checker lowers opaque `impl Trait` positions, gathers obligations, and compares inferred hidden types against declared bounds. Compiletest then validates either successful compilation/execution or the exact inline diagnostic expectations in this same source file.

## Dependencies

The test depends on compiletest configuration `edition: 2021`. The report intentionally does not rely on unlisted neighboring `.stderr`, `.fixed`, or harness files.

## Integration Points

This file integrates with Rust's `tests/ui` compiletest suite at its source path. Its inline attributes and `//@` directives select revisions, editions, feature gates, auxiliary crates, compile flags, or pass/fail behavior. Compiler areas touched by the test include RPITIT, return-position impl Trait in traits, synthetic associated types, impl Trait, opaque return types, return-position opaque inference, async trait methods, future-returning trait methods, lifetime capture in async desugaring, region inference, ... plus 5 more, and any named items above are the concrete hooks that force those compiler paths to run.

## Risks

the main risk is a silent regression from a pass test turning into an unexpected type-checking, resolution, or borrow-checking failure edition-specific capture or name-resolution rules must remain explicit RPITIT lowering creates synthetic associated items whose generics and implied bounds are easy to mis-map Because this is a minimized UI test, removing apparently unused items, comments that explain the issue, or expected-error annotations can erase the regression signal.

## Test and Build Signals

Primary signal: run the Rust UI test for `sources/rust/tests/ui/impl-trait/in-trait/assumed-wf-bounds-in-impl.rs` through compiletest, for example with `./x.py test tests/ui/impl-trait/in-trait/assumed-wf-bounds-in-impl.rs --stage 1` from a Rust checkout. Expected result is derived from the in-file directives: Compiletest directives in the file: `check-pass`; `edition: 2021`. The source has no inline `//~` diagnostics, so it is expected to compile according to its compiletest mode. A good update keeps the source minimized while preserving those pass/fail and diagnostic signals.
