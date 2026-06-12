# Research: sources/rust/tests/ui/impl-trait/upvar_captures.rs

## Purpose

`sources/rust/tests/ui/impl-trait/upvar_captures.rs` is a diagnostic/regression Rust compiler UI test focused on general `impl Trait` behavior covering opaque type inference, lifetime capture, trait solving, coercions, and diagnostics. It has 16 lines and 420 bytes, with local coverage centered on impl Trait, opaque return types, return-position opaque inference. Local comments note: ! This test used to ICE: rust-lang/rust#123255; ! Because the errors on \`C\` were ignored when trying; ! to compute the MIR of the closure, which thus ended; ! up with broken upvars.. Compiletest directives in the file: `edition:2021`. Inline diagnostic annotations expect 1 error; representative messages include `missing lifetime specifier`.

## Important APIs and Data Structures

The source declares fn: `a`, `c`; mod: `handlers`; struct: `C`. Important attributes include `crate_type = "lib"`. Relevant imports are none found in the source file, and extern crates are none found in the source file. The test data structures are deliberately small Rust items whose signatures, bounds, modules, macros, or opaque return types expose one compiler behavior.

## Control Flow

the named functions `a`, `c` are type-checked even when the test has no meaningful runtime path. the type checker lowers opaque `impl Trait` positions, gathers obligations, and compares inferred hidden types against declared bounds. the flow is expected to stop at the annotated diagnostics rather than producing an unannotated compiler failure. Compiletest then validates either successful compilation/execution or the exact inline diagnostic expectations in this same source file.

## Dependencies

The test depends on compiletest configuration `edition:2021`. The report intentionally does not rely on unlisted neighboring `.stderr`, `.fixed`, or harness files.

## Integration Points

This file integrates with Rust's `tests/ui` compiletest suite at its source path. Its inline attributes and `//@` directives select revisions, editions, feature gates, auxiliary crates, compile flags, or pass/fail behavior. Compiler areas touched by the test include impl Trait, opaque return types, return-position opaque inference, and any named items above are the concrete hooks that force those compiler paths to run.

## Risks

diagnostic wording and span placement are part of the intended signal, so compiler changes can require synchronized annotation updates edition-specific capture or name-resolution rules must remain explicit Because this is a minimized UI test, removing apparently unused items, comments that explain the issue, or expected-error annotations can erase the regression signal.

## Test and Build Signals

Primary signal: run the Rust UI test for `sources/rust/tests/ui/impl-trait/upvar_captures.rs` through compiletest, for example with `./x.py test tests/ui/impl-trait/upvar_captures.rs --stage 1` from a Rust checkout. Expected result is derived from the in-file directives: Compiletest directives in the file: `edition:2021`. Inline diagnostic annotations expect 1 error; representative messages include `missing lifetime specifier`. A good update keeps the source minimized while preserving those pass/fail and diagnostic signals.
