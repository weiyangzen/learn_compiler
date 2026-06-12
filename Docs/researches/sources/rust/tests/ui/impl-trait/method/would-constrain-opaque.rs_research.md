# Research: sources/rust/tests/ui/impl-trait/method/would-constrain-opaque.rs

## Purpose

`sources/rust/tests/ui/impl-trait/method/would-constrain-opaque.rs` is a diagnostic/regression Rust compiler UI test focused on method lookup and autoderef behavior when the receiver or return type involves `impl Trait` opaques. It has 40 lines and 1007 bytes, with local coverage centered on impl Trait, opaque return types, return-position opaque inference, region inference, outlives requirements, placeholder and bound-region handling. Local comments note: If we don't treat \`impl Sized\` as rigid, the first call would; resolve to the trait method, constraining the opaque, while the; second call would resolve to the inherent method.; // We avoid cases like this by rejecting candidates which constrain. Compiletest directives in the file: `revisions: current next`; `[next] compile-flags: -Znext-solver`; `edition: 2015`. Inline diagnostic annotations expect 2 error; representative messages include `no method named \`method\` found for reference`.

## Important APIs and Data Structures

The source declares fn: `method`, `define_opaque`, `main`; impl: `Trait`, `Foo`; struct: `Foo`; trait: `Trait`. Important attributes include none found in the source file. Relevant imports are none found in the source file, and extern crates are none found in the source file. The test data structures are deliberately small Rust items whose signatures, bounds, modules, macros, or opaque return types expose one compiler behavior.

## Control Flow

`main` is the concrete entry point used to force type checking, name resolution, or execution of the scenario. the type checker lowers opaque `impl Trait` positions, gathers obligations, and compares inferred hidden types against declared bounds. the flow is expected to stop at the annotated diagnostics rather than producing an unannotated compiler failure. Compiletest then validates either successful compilation/execution or the exact inline diagnostic expectations in this same source file.

## Dependencies

The test depends on compiletest configuration `revisions: current next`, `[next] compile-flags: -Znext-solver`, `edition: 2015`. The report intentionally does not rely on unlisted neighboring `.stderr`, `.fixed`, or harness files.

## Integration Points

This file integrates with Rust's `tests/ui` compiletest suite at its source path. Its inline attributes and `//@` directives select revisions, editions, feature gates, auxiliary crates, compile flags, or pass/fail behavior. Compiler areas touched by the test include impl Trait, opaque return types, return-position opaque inference, region inference, outlives requirements, placeholder and bound-region handling, and any named items above are the concrete hooks that force those compiler paths to run.

## Risks

diagnostic wording and span placement are part of the intended signal, so compiler changes can require synchronized annotation updates next-solver revisions can diverge from the current solver and make obligation ordering visible edition-specific capture or name-resolution rules must remain explicit Because this is a minimized UI test, removing apparently unused items, comments that explain the issue, or expected-error annotations can erase the regression signal.

## Test and Build Signals

Primary signal: run the Rust UI test for `sources/rust/tests/ui/impl-trait/method/would-constrain-opaque.rs` through compiletest, for example with `./x.py test tests/ui/impl-trait/method/would-constrain-opaque.rs --stage 1` from a Rust checkout. Expected result is derived from the in-file directives: Compiletest directives in the file: `revisions: current next`; `[next] compile-flags: -Znext-solver`; `edition: 2015`. Inline diagnostic annotations expect 2 error; representative messages include `no method named \`method\` found for reference`. A good update keeps the source minimized while preserving those pass/fail and diagnostic signals.
