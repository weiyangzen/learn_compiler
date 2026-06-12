# Research: sources/rust/tests/ui/impl-trait/precise-capturing/migration-note.rs

## Purpose

`sources/rust/tests/ui/impl-trait/precise-capturing/migration-note.rs` is a diagnostic/regression Rust compiler UI test focused on precise `use<...>` capture syntax for `impl Trait`, including editions, diagnostics, and RPITIT interactions. It has 206 lines and 6775 bytes, with local coverage centered on impl Trait, opaque return types, return-position opaque inference, region inference, outlives requirements, placeholder and bound-region handling, import resolution, glob import ambiguity, visibility and name lookup. Local comments note: FIXME: This doesn't display a useful Rust 2024 suggestion :(. Compiletest directives in the file: `edition: 2024`. Inline diagnostic annotations expect 13 error, 73 note; representative messages include `in this expansion of desugaring of \`impl Trait\``; `this call may capture more lifetimes than intended`; `immutable borrow occurs here`; `cannot borrow \`x\` as mutable because it is also borrowed as immutable`; `mutable borrow occurs here`; `... plus 32 more`.

## Important APIs and Data Structures

The source declares fn: `display_len`, `conflicting_borrow`, `needs_static`, `is_moved`, `mv`, `display_len_mut`, `conflicting_borrow_mut`, `... plus 13 more`; struct: `S`, `Z`. Important attributes include none found in the source file. Relevant imports are `std::fmt::Display`, and extern crates are none found in the source file. The test data structures are deliberately small Rust items whose signatures, bounds, modules, macros, or opaque return types expose one compiler behavior.

## Control Flow

`main` is the concrete entry point used to force type checking, name resolution, or execution of the scenario. the type checker lowers opaque `impl Trait` positions, gathers obligations, and compares inferred hidden types against declared bounds. the flow is expected to stop at the annotated diagnostics rather than producing an unannotated compiler failure. Compiletest then validates either successful compilation/execution or the exact inline diagnostic expectations in this same source file.

## Dependencies

The test depends on imports `std::fmt::Display`; compiletest configuration `edition: 2024`. The report intentionally does not rely on unlisted neighboring `.stderr`, `.fixed`, or harness files.

## Integration Points

This file integrates with Rust's `tests/ui` compiletest suite at its source path. Its inline attributes and `//@` directives select revisions, editions, feature gates, auxiliary crates, compile flags, or pass/fail behavior. Compiler areas touched by the test include impl Trait, opaque return types, return-position opaque inference, region inference, outlives requirements, placeholder and bound-region handling, import resolution, glob import ambiguity, visibility and name lookup, and any named items above are the concrete hooks that force those compiler paths to run.

## Risks

diagnostic wording and span placement are part of the intended signal, so compiler changes can require synchronized annotation updates edition-specific capture or name-resolution rules must remain explicit small changes in prelude, glob precedence, or macro namespace rules can alter the ambiguity outcome Because this is a minimized UI test, removing apparently unused items, comments that explain the issue, or expected-error annotations can erase the regression signal.

## Test and Build Signals

Primary signal: run the Rust UI test for `sources/rust/tests/ui/impl-trait/precise-capturing/migration-note.rs` through compiletest, for example with `./x.py test tests/ui/impl-trait/precise-capturing/migration-note.rs --stage 1` from a Rust checkout. Expected result is derived from the in-file directives: Compiletest directives in the file: `edition: 2024`. Inline diagnostic annotations expect 13 error, 73 note; representative messages include `in this expansion of desugaring of \`impl Trait\``; `this call may capture more lifetimes than intended`; `immutable borrow occurs here`; `cannot borrow \`x\` as mutable because it is also borrowed as immutable`; `mutable borrow occurs here`; `... plus 32 more`. A good update keeps the source minimized while preserving those pass/fail and diagnostic signals.
