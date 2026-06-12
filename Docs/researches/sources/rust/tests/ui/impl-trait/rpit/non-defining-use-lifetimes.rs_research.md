# Research: sources/rust/tests/ui/impl-trait/rpit/non-defining-use-lifetimes.rs

## Purpose

`sources/rust/tests/ui/impl-trait/rpit/non-defining-use-lifetimes.rs` is a diagnostic/regression Rust compiler UI test focused on return-position `impl Trait` capture, defining-use, and lifetime inheritance behavior. It has 37 lines and 1053 bytes, with local coverage centered on impl Trait, opaque return types, return-position opaque inference, region inference, outlives requirements, placeholder and bound-region handling, import resolution, glob import ambiguity, visibility and name lookup. Local comments note: issue: #111935; Lt indirection is necessary to make the lifetime of the function late-bound,; in order to bypass some other bugs.; invalid defining use: Opaque<'static> := (). No compiletest directives are present, so default UI-test behavior and inline diagnostics determine the expected result. Inline diagnostic annotations expect 3 error; representative messages include `expected generic lifetime parameter, found \`'static\``; `expected generic lifetime parameter, found \`'_\``; `non-defining opaque type use in defining scope`.

## Important APIs and Data Structures

The source declares fn: `foo`, `main`; mod: `statik`, `infer`, `equal`; type: `Lt`. Important attributes include `allow(unconditional_recursion)`. Relevant imports are `super::*`, and extern crates are none found in the source file. The test data structures are deliberately small Rust items whose signatures, bounds, modules, macros, or opaque return types expose one compiler behavior.

## Control Flow

`main` is the concrete entry point used to force type checking, name resolution, or execution of the scenario. the type checker lowers opaque `impl Trait` positions, gathers obligations, and compares inferred hidden types against declared bounds. the flow is expected to stop at the annotated diagnostics rather than producing an unannotated compiler failure. Compiletest then validates either successful compilation/execution or the exact inline diagnostic expectations in this same source file.

## Dependencies

The test depends on imports `super::*`. The report intentionally does not rely on unlisted neighboring `.stderr`, `.fixed`, or harness files.

## Integration Points

This file integrates with Rust's `tests/ui` compiletest suite at its source path. Its inline attributes and `//@` directives select revisions, editions, feature gates, auxiliary crates, compile flags, or pass/fail behavior. Compiler areas touched by the test include impl Trait, opaque return types, return-position opaque inference, region inference, outlives requirements, placeholder and bound-region handling, import resolution, glob import ambiguity, visibility and name lookup, and any named items above are the concrete hooks that force those compiler paths to run.

## Risks

diagnostic wording and span placement are part of the intended signal, so compiler changes can require synchronized annotation updates small changes in prelude, glob precedence, or macro namespace rules can alter the ambiguity outcome Because this is a minimized UI test, removing apparently unused items, comments that explain the issue, or expected-error annotations can erase the regression signal.

## Test and Build Signals

Primary signal: run the Rust UI test for `sources/rust/tests/ui/impl-trait/rpit/non-defining-use-lifetimes.rs` through compiletest, for example with `./x.py test tests/ui/impl-trait/rpit/non-defining-use-lifetimes.rs --stage 1` from a Rust checkout. Expected result is derived from the in-file directives: No compiletest directives are present, so default UI-test behavior and inline diagnostics determine the expected result. Inline diagnostic annotations expect 3 error; representative messages include `expected generic lifetime parameter, found \`'static\``; `expected generic lifetime parameter, found \`'_\``; `non-defining opaque type use in defining scope`. A good update keeps the source minimized while preserving those pass/fail and diagnostic signals.
