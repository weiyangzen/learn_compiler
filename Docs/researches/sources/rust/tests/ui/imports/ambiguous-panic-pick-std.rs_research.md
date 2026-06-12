# Research: sources/rust/tests/ui/imports/ambiguous-panic-pick-std.rs

## Purpose

`sources/rust/tests/ui/imports/ambiguous-panic-pick-std.rs` is a diagnostic/regression Rust compiler UI test focused on import, glob, extern prelude, visibility, macro, and ambiguous name-resolution behavior. It has 14 lines and 431 bytes, with local coverage centered on import resolution, glob import ambiguity, visibility and name lookup. Compiletest directives in the file: `edition: 2018`; `check-pass`. Inline diagnostic annotations expect 3 warning; representative messages include `: \`panic\` is ambiguous [ambiguous_panic_imports]`; `: this was previously accepted by the compiler but is being phased out; it will become a hard error in a future release!`; `: panic message is not a string literal [non_fmt_panics]`.

## Important APIs and Data Structures

The source declares fn: `f`. Important attributes include `crate_type = "lib"`, `no_std`. Relevant imports are `::std::prelude::v1::*`, and extern crates are `std`. The test data structures are deliberately small Rust items whose signatures, bounds, modules, macros, or opaque return types expose one compiler behavior.

## Control Flow

the named functions `f` are type-checked even when the test has no meaningful runtime path. the resolver builds module/import namespaces, expands any glob imports, then checks ambiguity or visibility at use sites. the flow is expected to stop at the annotated diagnostics rather than producing an unannotated compiler failure. Compiletest then validates either successful compilation/execution or the exact inline diagnostic expectations in this same source file.

## Dependencies

The test depends on extern crates `std`; imports `::std::prelude::v1::*`; compiletest configuration `edition: 2018`. The report intentionally does not rely on unlisted neighboring `.stderr`, `.fixed`, or harness files.

## Integration Points

This file integrates with Rust's `tests/ui` compiletest suite at its source path. Its inline attributes and `//@` directives select revisions, editions, feature gates, auxiliary crates, compile flags, or pass/fail behavior. Compiler areas touched by the test include import resolution, glob import ambiguity, visibility and name lookup, and any named items above are the concrete hooks that force those compiler paths to run.

## Risks

diagnostic wording and span placement are part of the intended signal, so compiler changes can require synchronized annotation updates edition-specific capture or name-resolution rules must remain explicit small changes in prelude, glob precedence, or macro namespace rules can alter the ambiguity outcome Because this is a minimized UI test, removing apparently unused items, comments that explain the issue, or expected-error annotations can erase the regression signal.

## Test and Build Signals

Primary signal: run the Rust UI test for `sources/rust/tests/ui/imports/ambiguous-panic-pick-std.rs` through compiletest, for example with `./x.py test tests/ui/imports/ambiguous-panic-pick-std.rs --stage 1` from a Rust checkout. Expected result is derived from the in-file directives: Compiletest directives in the file: `edition: 2018`; `check-pass`. Inline diagnostic annotations expect 3 warning; representative messages include `: \`panic\` is ambiguous [ambiguous_panic_imports]`; `: this was previously accepted by the compiler but is being phased out; it will become a hard error in a future release!`; `: panic message is not a string literal [non_fmt_panics]`. A good update keeps the source minimized while preserving those pass/fail and diagnostic signals.
