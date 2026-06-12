# Research: sources/rust/tests/ui/imports/absolute-paths-in-nested-use-groups.rs

## Purpose

`sources/rust/tests/ui/imports/absolute-paths-in-nested-use-groups.rs` is a diagnostic/regression Rust compiler UI test focused on import, glob, extern prelude, visibility, macro, and ambiguous name-resolution behavior. It has 14 lines and 332 bytes, with local coverage centered on import resolution, glob import ambiguity, visibility and name lookup. No compiletest directives are present, so default UI-test behavior and inline diagnostics determine the expected result. Inline diagnostic annotations expect 3 error; representative messages include `: crate root in paths can only be used in start position`; `: \`super\` in paths can only be used in start position`; `: \`self\` in paths can only be used in start position or last position`.

## Important APIs and Data Structures

The source declares fn: `main`; mod: `foo`. Important attributes include `allow(unused_imports)`. Relevant imports are `foo::{ ::bar, //~^ ERROR: crate root in paths can only be used in start position super::bar, //~^ ERROR: \`super\` in paths can only be used in start position self::bar, //~^ ERROR: \`self\` in paths can only be used in start position or last position }`, and extern crates are none found in the source file. The test data structures are deliberately small Rust items whose signatures, bounds, modules, macros, or opaque return types expose one compiler behavior.

## Control Flow

`main` is the concrete entry point used to force type checking, name resolution, or execution of the scenario. the resolver builds module/import namespaces, expands any glob imports, then checks ambiguity or visibility at use sites. the flow is expected to stop at the annotated diagnostics rather than producing an unannotated compiler failure. Compiletest then validates either successful compilation/execution or the exact inline diagnostic expectations in this same source file.

## Dependencies

The test depends on imports `foo::{ ::bar, //~^ ERROR: crate root in paths can only be used in start position super::bar, //~^ ERROR: \`super\` in paths can only be used in start position self::bar, //~^ ERROR: \`self\` in paths can only be used in start position or last position }`. The report intentionally does not rely on unlisted neighboring `.stderr`, `.fixed`, or harness files.

## Integration Points

This file integrates with Rust's `tests/ui` compiletest suite at its source path. Its inline attributes and `//@` directives select revisions, editions, feature gates, auxiliary crates, compile flags, or pass/fail behavior. Compiler areas touched by the test include import resolution, glob import ambiguity, visibility and name lookup, and any named items above are the concrete hooks that force those compiler paths to run.

## Risks

diagnostic wording and span placement are part of the intended signal, so compiler changes can require synchronized annotation updates small changes in prelude, glob precedence, or macro namespace rules can alter the ambiguity outcome Because this is a minimized UI test, removing apparently unused items, comments that explain the issue, or expected-error annotations can erase the regression signal.

## Test and Build Signals

Primary signal: run the Rust UI test for `sources/rust/tests/ui/imports/absolute-paths-in-nested-use-groups.rs` through compiletest, for example with `./x.py test tests/ui/imports/absolute-paths-in-nested-use-groups.rs --stage 1` from a Rust checkout. Expected result is derived from the in-file directives: No compiletest directives are present, so default UI-test behavior and inline diagnostics determine the expected result. Inline diagnostic annotations expect 3 error; representative messages include `: crate root in paths can only be used in start position`; `: \`super\` in paths can only be used in start position`; `: \`self\` in paths can only be used in start position or last position`. A good update keeps the source minimized while preserving those pass/fail and diagnostic signals.
