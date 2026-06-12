# Research: sources/rust/tests/ui/imports/ambiguous-17.rs

## Purpose

`sources/rust/tests/ui/imports/ambiguous-17.rs` is a diagnostic/regression Rust compiler UI test focused on import, glob, extern prelude, visibility, macro, and ambiguous name-resolution behavior. It has 29 lines and 561 bytes, with local coverage centered on import resolution, glob import ambiguity, visibility and name lookup, macro expansion, macro namespace resolution, generated items. Local comments note: https://github.com/rust-lang/rust/pull/113099#issuecomment-1638206152. Compiletest directives in the file: `edition:2015`. Inline diagnostic annotations expect 1 error, 2 warning; representative messages include `ambiguous glob re-exports`; `\`id\` is ambiguous`; `this was previously accepted by the compiler but is being phased out; it will become a hard error in a future release!`.

## Important APIs and Data Structures

The source declares fn: `id`, `main`; macro_rules: `m`; mod: `evp`, `handwritten`. Important attributes include none found in the source file. Relevant imports are `evp::*`, `handwritten::*`, `*`, `handwritten::evp::*`, and extern crates are none found in the source file. The test data structures are deliberately small Rust items whose signatures, bounds, modules, macros, or opaque return types expose one compiler behavior.

## Control Flow

`main` is the concrete entry point used to force type checking, name resolution, or execution of the scenario. macro expansion occurs before the name-resolution or type-checking condition being tested. the resolver builds module/import namespaces, expands any glob imports, then checks ambiguity or visibility at use sites. the flow is expected to stop at the annotated diagnostics rather than producing an unannotated compiler failure. Compiletest then validates either successful compilation/execution or the exact inline diagnostic expectations in this same source file.

## Dependencies

The test depends on imports `evp::*`, `handwritten::*`, `*`, `handwritten::evp::*`; compiletest configuration `edition:2015`. The report intentionally does not rely on unlisted neighboring `.stderr`, `.fixed`, or harness files.

## Integration Points

This file integrates with Rust's `tests/ui` compiletest suite at its source path. Its inline attributes and `//@` directives select revisions, editions, feature gates, auxiliary crates, compile flags, or pass/fail behavior. Compiler areas touched by the test include import resolution, glob import ambiguity, visibility and name lookup, macro expansion, macro namespace resolution, generated items, and any named items above are the concrete hooks that force those compiler paths to run.

## Risks

diagnostic wording and span placement are part of the intended signal, so compiler changes can require synchronized annotation updates edition-specific capture or name-resolution rules must remain explicit small changes in prelude, glob precedence, or macro namespace rules can alter the ambiguity outcome Because this is a minimized UI test, removing apparently unused items, comments that explain the issue, or expected-error annotations can erase the regression signal.

## Test and Build Signals

Primary signal: run the Rust UI test for `sources/rust/tests/ui/imports/ambiguous-17.rs` through compiletest, for example with `./x.py test tests/ui/imports/ambiguous-17.rs --stage 1` from a Rust checkout. Expected result is derived from the in-file directives: Compiletest directives in the file: `edition:2015`. Inline diagnostic annotations expect 1 error, 2 warning; representative messages include `ambiguous glob re-exports`; `\`id\` is ambiguous`; `this was previously accepted by the compiler but is being phased out; it will become a hard error in a future release!`. A good update keeps the source minimized while preserving those pass/fail and diagnostic signals.
