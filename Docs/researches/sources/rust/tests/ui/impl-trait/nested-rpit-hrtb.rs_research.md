# Research: sources/rust/tests/ui/impl-trait/nested-rpit-hrtb.rs

## Purpose

`sources/rust/tests/ui/impl-trait/nested-rpit-hrtb.rs` is a diagnostic/regression Rust compiler UI test focused on general `impl Trait` behavior covering opaque type inference, lifetime capture, trait solving, coercions, and diagnostics. It has 67 lines and 2318 bytes, with local coverage centered on impl Trait, opaque return types, return-position opaque inference, region inference, outlives requirements, placeholder and bound-region handling, import resolution, glob import ambiguity, visibility and name lookup. Local comments note: Test the interaction between rested RPIT and HRTB.; Alternative version of \`Foo\` whose impl uses \`'a\`.; This is not supported.. No compiletest directives are present, so default UI-test behavior and inline diagnostics determine the expected result. Inline diagnostic annotations expect 9 error; representative messages include `\`impl Trait\` cannot capture higher-ranked lifetime from outer \`impl Trait\``; `the trait bound \`for<'a> &'a (): Qux<'b>\` is not satisfied`; `implementation of \`Bar\` is not general enough`; `use of undeclared lifetime name \`'b\` [E0261]`; `: the trait bound \`for<'a, 'b> &'a (): Qux<'b>\` is not satisfied`.

## Important APIs and Data Structures

The source declares fn: `one_hrtb_outlives`, `one_hrtb_trait_param`, `one_hrtb_outlives_uses`, `one_hrtb_trait_param_uses`, `one_hrtb_mention_fn_trait_param`, `one_hrtb_mention_fn_outlives`, `one_hrtb_mention_fn_trait_param_uses`, `... plus 6 more`; impl: `Foo`, `Qux`; trait: `Foo`, `Bar`, `Qux`; type: `Assoc`. Important attributes include none found in the source file. Relevant imports are none found in the source file, and extern crates are none found in the source file. The test data structures are deliberately small Rust items whose signatures, bounds, modules, macros, or opaque return types expose one compiler behavior.

## Control Flow

`main` is the concrete entry point used to force type checking, name resolution, or execution of the scenario. the type checker lowers opaque `impl Trait` positions, gathers obligations, and compares inferred hidden types against declared bounds. the flow is expected to stop at the annotated diagnostics rather than producing an unannotated compiler failure. Compiletest then validates either successful compilation/execution or the exact inline diagnostic expectations in this same source file.

## Dependencies

The test depends on standard library/prelude facilities and the compiler UI harness. The report intentionally does not rely on unlisted neighboring `.stderr`, `.fixed`, or harness files.

## Integration Points

This file integrates with Rust's `tests/ui` compiletest suite at its source path. Its inline attributes and `//@` directives select revisions, editions, feature gates, auxiliary crates, compile flags, or pass/fail behavior. Compiler areas touched by the test include impl Trait, opaque return types, return-position opaque inference, region inference, outlives requirements, placeholder and bound-region handling, import resolution, glob import ambiguity, visibility and name lookup, and any named items above are the concrete hooks that force those compiler paths to run.

## Risks

diagnostic wording and span placement are part of the intended signal, so compiler changes can require synchronized annotation updates small changes in prelude, glob precedence, or macro namespace rules can alter the ambiguity outcome Because this is a minimized UI test, removing apparently unused items, comments that explain the issue, or expected-error annotations can erase the regression signal.

## Test and Build Signals

Primary signal: run the Rust UI test for `sources/rust/tests/ui/impl-trait/nested-rpit-hrtb.rs` through compiletest, for example with `./x.py test tests/ui/impl-trait/nested-rpit-hrtb.rs --stage 1` from a Rust checkout. Expected result is derived from the in-file directives: No compiletest directives are present, so default UI-test behavior and inline diagnostics determine the expected result. Inline diagnostic annotations expect 9 error; representative messages include `\`impl Trait\` cannot capture higher-ranked lifetime from outer \`impl Trait\``; `the trait bound \`for<'a> &'a (): Qux<'b>\` is not satisfied`; `implementation of \`Bar\` is not general enough`; `use of undeclared lifetime name \`'b\` [E0261]`; `: the trait bound \`for<'a, 'b> &'a (): Qux<'b>\` is not satisfied`. A good update keeps the source minimized while preserving those pass/fail and diagnostic signals.
