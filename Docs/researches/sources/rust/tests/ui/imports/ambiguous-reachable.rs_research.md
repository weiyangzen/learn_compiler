# Research: sources/rust/tests/ui/imports/ambiguous-reachable.rs

## Purpose

`sources/rust/tests/ui/imports/ambiguous-reachable.rs` is a passing Rust compiler UI test focused on import, glob, extern prelude, visibility, macro, and ambiguous name-resolution behavior. It has 8 lines and 186 bytes, with local coverage centered on import resolution, glob import ambiguity, visibility and name lookup. Compiletest directives in the file: `build-pass`; `aux-crate: ambiguous_reachable_extern=ambiguous-reachable-extern.rs`. The source has no inline `//~` diagnostics, so it is expected to compile according to its compiletest mode.

## Important APIs and Data Structures

The source declares fn: `main`. Important attributes include `allow(ambiguous_glob_imports)`. Relevant imports are none found in the source file, and extern crates are none found in the source file. The test data structures are deliberately small Rust items whose signatures, bounds, modules, macros, or opaque return types expose one compiler behavior.

## Control Flow

`main` is the concrete entry point used to force type checking, name resolution, or execution of the scenario. the resolver builds module/import namespaces, expands any glob imports, then checks ambiguity or visibility at use sites. Compiletest then validates either successful compilation/execution or the exact inline diagnostic expectations in this same source file.

## Dependencies

The test depends on compiletest configuration `aux-crate: ambiguous_reachable_extern=ambiguous-reachable-extern.rs`. The report intentionally does not rely on unlisted neighboring `.stderr`, `.fixed`, or harness files.

## Integration Points

This file integrates with Rust's `tests/ui` compiletest suite at its source path. Its inline attributes and `//@` directives select revisions, editions, feature gates, auxiliary crates, compile flags, or pass/fail behavior. Compiler areas touched by the test include import resolution, glob import ambiguity, visibility and name lookup, and any named items above are the concrete hooks that force those compiler paths to run.

## Risks

the main risk is a silent regression from a pass test turning into an unexpected type-checking, resolution, or borrow-checking failure small changes in prelude, glob precedence, or macro namespace rules can alter the ambiguity outcome Because this is a minimized UI test, removing apparently unused items, comments that explain the issue, or expected-error annotations can erase the regression signal.

## Test and Build Signals

Primary signal: run the Rust UI test for `sources/rust/tests/ui/imports/ambiguous-reachable.rs` through compiletest, for example with `./x.py test tests/ui/imports/ambiguous-reachable.rs --stage 1` from a Rust checkout. Expected result is derived from the in-file directives: Compiletest directives in the file: `build-pass`; `aux-crate: ambiguous_reachable_extern=ambiguous-reachable-extern.rs`. The source has no inline `//~` diagnostics, so it is expected to compile according to its compiletest mode. A good update keeps the source minimized while preserving those pass/fail and diagnostic signals.
