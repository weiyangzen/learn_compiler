# Research: sources/rust/tests/ui/imports/ambiguous-import-visibility-macro.rs

## Purpose

`sources/rust/tests/ui/imports/ambiguous-import-visibility-macro.rs` is a diagnostic/regression Rust compiler UI test focused on import, glob, extern prelude, visibility, macro, and ambiguous name-resolution behavior. It has 19 lines and 554 bytes, with local coverage centered on import resolution, glob import ambiguity, visibility and name lookup, macro expansion, macro namespace resolution, generated items. Compiletest directives in the file: `check-pass`; `edition:2018`; `proc-macro: same-res-ambigious-extern-macro.rs`. Inline diagnostic annotations expect 2 warning; representative messages include `ambiguous import visibility`; `this was previously accepted`.

## Important APIs and Data Structures

The source declares fn: `main`; macro_rules: `globbing`; trait: `RustEmbed`. Important attributes include `macro_use`. Relevant imports are `same_res_ambigious_extern_macro::*`, `RustEmbed as Embed`, and extern crates are `same_res_ambigious_extern_macro`. The test data structures are deliberately small Rust items whose signatures, bounds, modules, macros, or opaque return types expose one compiler behavior.

## Control Flow

`main` is the concrete entry point used to force type checking, name resolution, or execution of the scenario. macro expansion occurs before the name-resolution or type-checking condition being tested. the resolver builds module/import namespaces, expands any glob imports, then checks ambiguity or visibility at use sites. the flow is expected to stop at the annotated diagnostics rather than producing an unannotated compiler failure. Compiletest then validates either successful compilation/execution or the exact inline diagnostic expectations in this same source file.

## Dependencies

The test depends on extern crates `same_res_ambigious_extern_macro`; imports `same_res_ambigious_extern_macro::*`, `RustEmbed as Embed`; compiletest configuration `edition:2018`, `proc-macro: same-res-ambigious-extern-macro.rs`. The report intentionally does not rely on unlisted neighboring `.stderr`, `.fixed`, or harness files.

## Integration Points

This file integrates with Rust's `tests/ui` compiletest suite at its source path. Its inline attributes and `//@` directives select revisions, editions, feature gates, auxiliary crates, compile flags, or pass/fail behavior. Compiler areas touched by the test include import resolution, glob import ambiguity, visibility and name lookup, macro expansion, macro namespace resolution, generated items, and any named items above are the concrete hooks that force those compiler paths to run.

## Risks

diagnostic wording and span placement are part of the intended signal, so compiler changes can require synchronized annotation updates edition-specific capture or name-resolution rules must remain explicit small changes in prelude, glob precedence, or macro namespace rules can alter the ambiguity outcome Because this is a minimized UI test, removing apparently unused items, comments that explain the issue, or expected-error annotations can erase the regression signal.

## Test and Build Signals

Primary signal: run the Rust UI test for `sources/rust/tests/ui/imports/ambiguous-import-visibility-macro.rs` through compiletest, for example with `./x.py test tests/ui/imports/ambiguous-import-visibility-macro.rs --stage 1` from a Rust checkout. Expected result is derived from the in-file directives: Compiletest directives in the file: `check-pass`; `edition:2018`; `proc-macro: same-res-ambigious-extern-macro.rs`. Inline diagnostic annotations expect 2 warning; representative messages include `ambiguous import visibility`; `this was previously accepted`. A good update keeps the source minimized while preserving those pass/fail and diagnostic signals.
