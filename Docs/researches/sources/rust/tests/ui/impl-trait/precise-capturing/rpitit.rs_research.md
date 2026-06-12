# Research: sources/rust/tests/ui/impl-trait/precise-capturing/rpitit.rs

## Purpose

`sources/rust/tests/ui/impl-trait/precise-capturing/rpitit.rs` is a diagnostic/regression Rust compiler UI test focused on precise `use<...>` capture syntax for `impl Trait`, including editions, diagnostics, and RPITIT interactions. It has 32 lines and 938 bytes, with local coverage centered on RPITIT, return-position impl Trait in traits, synthetic associated types, impl Trait, opaque return types, return-position opaque inference, region inference, outlives requirements, placeholder and bound-region handling, import resolution, ... plus 2 more. Local comments note: RPITITs don't have variances in their GATs, so they always relate invariantly; and act as if they capture all their args.; To fix this soundly, we need to make sure that all the trait header args; remain captured, since they affect trait selection.. No compiletest directives are present, so default UI-test behavior and inline diagnostics determine the expected result. Inline diagnostic annotations expect 3 error; representative messages include `\`impl Trait\` captures lifetime parameter, but it is not mentioned in \`use<...>\` precise captures list`; `lifetime may not live long enough`.

## Important APIs and Data Structures

The source declares fn: `eq_types`, `hello`, `trait_lt`, `method_lt`, `main`; trait: `TraitLt`, `MethodLt`. Important attributes include none found in the source file. Relevant imports are none found in the source file, and extern crates are none found in the source file. The test data structures are deliberately small Rust items whose signatures, bounds, modules, macros, or opaque return types expose one compiler behavior.

## Control Flow

`main` is the concrete entry point used to force type checking, name resolution, or execution of the scenario. the type checker lowers opaque `impl Trait` positions, gathers obligations, and compares inferred hidden types against declared bounds. the flow is expected to stop at the annotated diagnostics rather than producing an unannotated compiler failure. Compiletest then validates either successful compilation/execution or the exact inline diagnostic expectations in this same source file.

## Dependencies

The test depends on standard library/prelude facilities and the compiler UI harness. The report intentionally does not rely on unlisted neighboring `.stderr`, `.fixed`, or harness files.

## Integration Points

This file integrates with Rust's `tests/ui` compiletest suite at its source path. Its inline attributes and `//@` directives select revisions, editions, feature gates, auxiliary crates, compile flags, or pass/fail behavior. Compiler areas touched by the test include RPITIT, return-position impl Trait in traits, synthetic associated types, impl Trait, opaque return types, return-position opaque inference, region inference, outlives requirements, placeholder and bound-region handling, import resolution, ... plus 2 more, and any named items above are the concrete hooks that force those compiler paths to run.

## Risks

diagnostic wording and span placement are part of the intended signal, so compiler changes can require synchronized annotation updates RPITIT lowering creates synthetic associated items whose generics and implied bounds are easy to mis-map small changes in prelude, glob precedence, or macro namespace rules can alter the ambiguity outcome Because this is a minimized UI test, removing apparently unused items, comments that explain the issue, or expected-error annotations can erase the regression signal.

## Test and Build Signals

Primary signal: run the Rust UI test for `sources/rust/tests/ui/impl-trait/precise-capturing/rpitit.rs` through compiletest, for example with `./x.py test tests/ui/impl-trait/precise-capturing/rpitit.rs --stage 1` from a Rust checkout. Expected result is derived from the in-file directives: No compiletest directives are present, so default UI-test behavior and inline diagnostics determine the expected result. Inline diagnostic annotations expect 3 error; representative messages include `\`impl Trait\` captures lifetime parameter, but it is not mentioned in \`use<...>\` precise captures list`; `lifetime may not live long enough`. A good update keeps the source minimized while preserving those pass/fail and diagnostic signals.
