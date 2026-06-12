# Research: sources/rust/tests/ui/imports/ambiguous-trait-in-scope.rs

## Purpose

`sources/rust/tests/ui/imports/ambiguous-trait-in-scope.rs` is a diagnostic/regression Rust compiler UI test focused on import, glob, extern prelude, visibility, macro, and ambiguous name-resolution behavior. It has 84 lines and 3570 bytes, with local coverage centered on impl Trait, opaque return types, return-position opaque inference, import resolution, glob import ambiguity, visibility and name lookup. Local comments note: Create an ambiguous import for \`Trait\` in one order; Create an ambiguous import for \`Trait\` in another order. Compiletest directives in the file: `edition:2018`; `aux-crate:external=ambiguous-trait-reexport.rs`. Inline diagnostic annotations expect 7 error, 14 warning; representative messages include `Use of ambiguously glob imported trait \`Trait\` [ambiguous_glob_imported_traits]`; `this was previously accepted by the compiler but is being phased out; it will become a hard error in a future release!`; `: no method named \`method2\` found for type \`u8\` in the current scope`; `: no method named \`method1\` found for type \`u8\` in the current scope`.

## Important APIs and Data Structures

The source declares fn: `method1`, `method2`, `test1`, `test2`, `test_indirect_reexport`, `test_ambig_reexport`, `test_external`, `... plus 3 more`; impl: `Trait`; mod: `m1`, `m2`, `m1_reexport`, `m2_reexport`, `ambig_reexport`; trait: `Trait`. Important attributes include none found in the source file. Relevant imports are `crate::m1::Trait`, `crate::m2::Trait`, `crate::m1::*`, `crate::m2::*`, `m1::*`, `m2::*`, `m1_reexport::*`, `m2_reexport::*`, `... plus 6 more`, and extern crates are none found in the source file. The test data structures are deliberately small Rust items whose signatures, bounds, modules, macros, or opaque return types expose one compiler behavior.

## Control Flow

`main` is the concrete entry point used to force type checking, name resolution, or execution of the scenario. the resolver builds module/import namespaces, expands any glob imports, then checks ambiguity or visibility at use sites. the flow is expected to stop at the annotated diagnostics rather than producing an unannotated compiler failure. Compiletest then validates either successful compilation/execution or the exact inline diagnostic expectations in this same source file.

## Dependencies

The test depends on imports `crate::m1::Trait`, `crate::m2::Trait`, `crate::m1::*`, `crate::m2::*`, `m1::*`, `m2::*`, `m1_reexport::*`, `m2_reexport::*`, `... plus 6 more`; compiletest configuration `edition:2018`, `aux-crate:external=ambiguous-trait-reexport.rs`. The report intentionally does not rely on unlisted neighboring `.stderr`, `.fixed`, or harness files.

## Integration Points

This file integrates with Rust's `tests/ui` compiletest suite at its source path. Its inline attributes and `//@` directives select revisions, editions, feature gates, auxiliary crates, compile flags, or pass/fail behavior. Compiler areas touched by the test include impl Trait, opaque return types, return-position opaque inference, import resolution, glob import ambiguity, visibility and name lookup, and any named items above are the concrete hooks that force those compiler paths to run.

## Risks

diagnostic wording and span placement are part of the intended signal, so compiler changes can require synchronized annotation updates edition-specific capture or name-resolution rules must remain explicit small changes in prelude, glob precedence, or macro namespace rules can alter the ambiguity outcome Because this is a minimized UI test, removing apparently unused items, comments that explain the issue, or expected-error annotations can erase the regression signal.

## Test and Build Signals

Primary signal: run the Rust UI test for `sources/rust/tests/ui/imports/ambiguous-trait-in-scope.rs` through compiletest, for example with `./x.py test tests/ui/imports/ambiguous-trait-in-scope.rs --stage 1` from a Rust checkout. Expected result is derived from the in-file directives: Compiletest directives in the file: `edition:2018`; `aux-crate:external=ambiguous-trait-reexport.rs`. Inline diagnostic annotations expect 7 error, 14 warning; representative messages include `Use of ambiguously glob imported trait \`Trait\` [ambiguous_glob_imported_traits]`; `this was previously accepted by the compiler but is being phased out; it will become a hard error in a future release!`; `: no method named \`method2\` found for type \`u8\` in the current scope`; `: no method named \`method1\` found for type \`u8\` in the current scope`. A good update keeps the source minimized while preserving those pass/fail and diagnostic signals.
